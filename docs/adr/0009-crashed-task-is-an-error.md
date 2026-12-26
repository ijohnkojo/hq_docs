# ADR 0009: A crashed task is an error, a broken worker stops

**Status:** Accepted

## Context

[ADR 0006](0006-subprocess-per-task.md) runs each task in its own subprocess
so that a segfault or OOM kill costs one task and "the worker loop keeps
pulling". In practice the loop did not survive. A task that dies hard never
prints the IPC line ([ADR 0007](0007-stderr-last-line-ipc.md)), so
`_parse_exe_ipc` raised, and nothing caught it: the worker's `process` child
exited.

The worker's `heartbeat` child is a separate process and kept pinging. The
server therefore saw a healthy worker and never marked its tasks `lost`. The
crashed task stayed `running`, everything behind it stayed `queued`, and
`wait()`, which has no timeout, blocked forever. One segfault could hang a
whole coffea run.

Alternatives considered:

- **Report `lost` instead of `error`.** `lost` means nobody knows what
  happened to the task. Here the worker knows exactly: it has the exit code
  and the stderr.
- **A timeout in `wait()`.** Hides the hang instead of fixing it, and no
  default is right for both a 1 s and a 1 h chunk.
- **Restart a dead process loop inside the worker.** Keeps the worker up, but
  a loop that dies for a persistent reason (full disk, server gone) would
  restart forever while its tasks still look `running`.
- **Send heartbeats from the process loop.** One process, so they cannot
  disagree, but the loop blocks while a task runs, and every task longer than
  `HQ_WORKER_TIMEOUT` would be marked `lost`.

## Decision

Two rules, both in `src/hq/worker/worker.py`:

- **If `exe.py` exits without a valid IPC line, the worker reports the task as
  `error`** with `errorType: "TaskCrashed"`, the `exitCode`, and a message
  naming the signal and quoting the end of stderr. The loop then continues
  with the next task.
- **A worker runs only while all of its services run.** `run()` waits for the
  first child to exit, terminates the others, and raises. The heartbeat stops
  with the process loop, so the server's health sweep marks the worker's
  tasks `lost`.

So that the second rule does not make workers fragile, a failed heartbeat
request is logged and retried a second later instead of ending the loop.

## Consequences

- Crash isolation as promised in ADR 0006 now holds: a segfaulting or
  OOM-killed task fails alone, and `gather()` raises
  `Task N: TaskCrashed: ...` with the reason.
- Payloads that cannot be unpickled take the same path, since `exe.py` dies
  before it can report. The traceback is in the error message.
- The IPC check is stricter: the last stderr line must be a JSON object with a
  `taskStatus` of `success` or `error`, not just any JSON.
- `(possibly out of memory)` on a `SIGKILL` is a guess. The worker cannot tell
  the OOM killer from anyone else sending signal 9.
- Tradeoff accepted: a worker whose process loop fails for another reason, such
  as an unreachable server, now exits instead of idling as a zombie. Nothing
  restarts it; that belongs to whatever launched it (systemd, HTCondor).
- Still open: tasks are not retried, and if **every** worker on a queue is
  gone, its `queued` tasks stay `queued` and `wait()` still blocks.
- Covered by `tests/test_worker_crash.py` in the hq repository, which runs a
  real server and worker (`uv run pytest`).
