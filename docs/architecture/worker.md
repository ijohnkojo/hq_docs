# Worker internals

How an `HQWorker` pulls work, runs it in isolation, and reports back.
Code: `src/hq/worker/worker.py`,
`src/hq/worker/exe.py`.

## Worker anatomy

A worker is identified as `{hostname}-{pid}` (or an explicit `worker_id`).
`run(worker)` starts **two child processes**:

| Child | Loop |
|-------|------|
| `heartbeat` | `GET /status/{workerId}` every 1 s — the server records last-seen time |
| `process` | fetch tasks → execute each in a subprocess → report status |

The two live and die together: if either child exits, `run()` stops the other
and the worker exits with an error. Otherwise a worker whose process loop died
would keep heartbeating, and the server would never mark its tasks `lost`
([ADR 0009](../adr/0009-crashed-task-is-an-error.md)). A failed heartbeat
request does not count as an exit; it is logged and retried a second later.

Because the worker itself spawns children, the worker process **must be
non-daemon** — Python forbids daemonic processes from creating children.
Cleanup is handled with process groups instead (see Teardown below).

## The pull loop

```mermaid
flowchart TD
  Start([process loop]) --> Fetch["GET /tasks/fetch/{workerId}/{queue}/{n}"]
  Fetch --> Empty{taskIds empty?}
  Empty -->|"yes"| Sleep["sleep 1s (quiet, no log)"]
  Sleep --> Fetch
  Empty -->|"no"| Each["for each (taskId, payload)"]
  Each --> Tmp["write payload JSON to temp file"]
  Tmp --> Spawn["Popen(sys.executable, exe.py, taskId, payloadPath)"]
  Spawn --> Wait["communicate(): collect stderr"]
  Wait --> Parse["parse LAST stderr line as IPC JSON"]
  Parse --> Valid{valid IPC line?}
  Valid -->|"no, exe.py died"| Crash["status = error, errorType = TaskCrashed"]
  Crash --> Post
  Valid -->|"yes"| Result{success with taskResult?}
  Result -->|"yes"| WriteFS["write result to HQ_RESULT_DIR/{queue}/{id}.pkl, set resultPath"]
  Result -->|"no"| Post
  WriteFS --> Post["POST /tasks/status/{taskId} (no result blob)"]
  Post --> Each
  Each -->|"batch done"| Fetch
```

Details that matter:

- **Emptiness is `not taskIds`**, not `len(response) == 0` — the HTTP body is
  always `{"taskIds": [], "payloads": []}` (length 2), so checking dict length
  would never look empty.
- **Idle polls are silent.** Long-lived workers (e.g. on HTCondor) poll
  forever; logging every empty fetch is spam. The worker logs only when it
  actually receives tasks.
- `fetch_n_tasks` (default 3 under `HQExecutor`) controls how many tasks one
  pull may claim. Claimed tasks run **sequentially** within one worker;
  parallelism comes from running multiple workers.

## Task execution: one subprocess per task

Each task runs in a **fresh interpreter**:

```text
<sys.executable> src/hq/worker/exe.py <taskId> /tmp/xxxx.hq-payload.json
```

Why a subprocess ([ADR 0006](../adr/0006-subprocess-per-task.md)):

- a crashing/segfaulting task cannot kill the worker loop;
- the interpreter or environment could be swapped per task
  (e.g. `uv run --with ... exe.py`, or `source setup.sh && python exe.py ...`);
- a task can be re-run by hand for debugging: `python exe.py 1 payload.json`.

Three mechanics matter:

### 1. Payload via temp file (ARG_MAX)

Linux caps total argument size (`ARG_MAX`, often ~2 MB), and a cloudpickled
coffea `Runner` closure (work function + processor + retries wrapped in nested
`functools.partial`) can exceed it. The worker therefore writes the payload
JSON to a temp file and passes the **path** rather than the payload itself.
`exe.py` also accepts inline JSON when the argument starts with `[` (handy for
manual debugging). The temp file is deleted after the subprocess exits.

### 2. Import bootstrap

A fresh interpreter does not inherit the notebook/client `sys.path`. Two
mechanisms make sure `import hq` works in the subprocess:

- `exe.py` inserts its own `<repo>/src` (derived from `__file__`) into
  `sys.path` before importing `hq.util`;
- the worker's `Popen` env prepends `<repo>/src` to `PYTHONPATH`.

Analysis code (coffea, awkward, user modules) is **not** bootstrapped this
way — it must either be installed in the worker's environment or shipped by
value inside the pickle
([ADR 0005](../adr/0005-cloudpickle-by-value.md)).

### 3. stderr IPC contract (last line wins)

`exe.py` communicates its outcome to the parent worker over **stderr**, as a
single JSON object that must be the **last non-empty stderr line**:

```text
.../nanoaod.py:283: RuntimeWarning: Missing cross-reference index for ...   <- tolerated
.../nanoaod.py:322: RuntimeWarning: Branch Photon_mass already exists ...   <- tolerated
{"taskStatus": "success", "taskInfo": {...}, "taskResult": "..."}           <- the IPC line
```

Libraries (coffea/NanoAOD especially) print warnings to stderr, so the whole
stream cannot be parsed as JSON. `_parse_exe_ipc` takes the last non-empty
line only ([ADR 0007](../adr/0007-stderr-last-line-ipc.md)).

The IPC JSON contains:

| Field | Content |
|-------|---------|
| `taskStatus` | `"success"` or `"error"` |
| `taskInfo` | `runtime` (excludes deserialization), `peakRSS`; on error also `errorType`, `errorMessage`; on a crash also `exitCode`, and no `peakRSS` |
| `taskResult` | base64 cloudpickle of the return value (success only) |

If the last line is not such an object, `exe.py` died before it could report: a
segfault, an OOM kill, `os._exit`, or a payload that failed to unpickle. The
worker then writes the status itself, as an `error` with
`errorType: "TaskCrashed"`. The message names the signal or exit code and ends
with the last 2000 characters of stderr
([ADR 0009](../adr/0009-crashed-task-is-an-error.md)).

stdout is reserved for human-readable logs; `exe.py` never prints the result
value itself (coffea accumulators are huge).

The parent then **strips `taskResult`** before the HTTP status update: the
blob goes to `HQ_RESULT_DIR/{queue}/{taskId}.pkl` on the shared filesystem and
only the small `resultPath` key travels to the server. See
[results.md](results.md).

## Teardown (managed workers)

When `HQExecutor(manage_workers=True)` spawns local workers, each worker calls
`os.setsid()` at startup so it owns a process group containing its heartbeat
and process children. On context exit, `HQExecutor._stop_workers` sends
`killpg(SIGTERM)`, joins briefly, then `killpg(SIGKILL)` — the whole worker
tree dies promptly. Signaling the process group (rather than terminating only
the parent) guarantees the nested heartbeat/process children cannot outlive
the worker and keep polling the queue.

With `manage_workers=False` (HTCondor or other externally managed workers)
none of this applies: workers keep pulling forever and the client never owns
their lifecycle. This is local process hygiene, not a central scheduler —
the pull-queue philosophy is unchanged.

## Related

- [Task lifecycle](task-lifecycle.md) — states and fault recovery
- [Results](results.md) — where `taskResult` ends up
- [ADR 0006](../adr/0006-subprocess-per-task.md), [ADR 0007](../adr/0007-stderr-last-line-ipc.md), [ADR 0008](../adr/0008-managed-worker-teardown.md), [ADR 0009](../adr/0009-crashed-task-is-an-error.md)
- [Troubleshooting](../ops/troubleshooting.md)
