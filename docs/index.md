# hq documentation

hq is a small pull-based task queue for distributing Python work — built to
run HEP analysis (coffea) chunks, but generic at its core. Redis stores the
work, a Bun HTTP server fronts it, Python clients submit cloudpickled
callables, and Python workers fetch and run them.

This is the documentation index. Source code and runnable examples live in
the hq repository.

## Architecture

How the pieces work and talk to each other.

| Doc | One-liner |
|-----|-----------|
| [Overview](architecture/overview.md) | The three long-lived pieces (Redis, Bun server, Python), system diagram, Redis key model, HTTP endpoints |
| [Task lifecycle](architecture/task-lifecycle.md) | `queued → running → success/error/lost`, submit vs map, heavy-payload dedup, lost-task recovery |
| [Worker internals](architecture/worker.md) | Pull loop, one-subprocess-per-task via `exe.py`, stderr IPC contract, managed teardown |
| [Results](architecture/results.md) | Shared-filesystem result transport: `HQ_RESULT_DIR`, `resultPath` pointer, `gather` semantics |
| [CoffeaHQExecutor](architecture/coffea-executor.md) | Running `coffea.processor.Runner` on hq: `pickle_modules`, sizing guidance |
| [HistServ](architecture/histserv.md) | Optional remote histogram transport: workers fill a gRPC hist server, client snapshots |

## Architecture Decision Records

Why things are the way they are. Numbered and append-only: a changed decision
gets a new ADR that supersedes the old one, never an edit.

| ADR | Decision |
|-----|----------|
| [0001](adr/0001-pull-based-workers.md) | Pull-based workers over push scheduling |
| [0002](adr/0002-http-facade-over-redis.md) | HTTP facade (Bun) instead of direct Redis access |
| [0003](adr/0003-tls-self-signed-certs.md) | TLS via cert files + `verify=` passthrough |
| [0004](adr/0004-results-on-shared-fs.md) | Task results on a shared filesystem, pointer in status |
| [0005](adr/0005-cloudpickle-by-value.md) | Ship analysis code by value with cloudpickle |
| [0006](adr/0006-subprocess-per-task.md) | One subprocess per task via `exe.py` |
| [0007](adr/0007-stderr-last-line-ipc.md) | stderr last-line JSON IPC |
| [0008](adr/0008-managed-worker-teardown.md) | Managed-worker lifecycle via process groups |
| [0009](adr/0009-crashed-task-is-an-error.md) | A crashed task is an `error`, a broken worker stops |

## Operations

Standing hq up and keeping it healthy.

| Doc | One-liner |
|-----|-----------|
| [Deployment guide](ops/deployment.md) | Redis → TLS cert → Bun server → workers; systemd units; health checks; facility notes |
| [Configuration reference](ops/configuration.md) | Every env var and constructor knob, with defaults and sizing guidance |
| [Troubleshooting](ops/troubleshooting.md) | Symptom → cause → fix |

## Examples

Runnable examples in the hq repository:

| Path | What it shows |
|------|---------------|
| `example/simple/client_ex.py` | Minimal `HQExecutor`: submit, map, wait |
| `scripts/testrun.sh` | One-command end-to-end smoke over HTTPS |
| `example/coffea_hq_runner_smoke.py` | Smallest real coffea `Runner` job on hq |
| `example/agc_hq_vs_futures.py` | AGC subset: hq vs FuturesExecutor, histogram equality check |
| `example/histserv_hq_smoke.py` | Ship a histserv `RemoteHist` through an hq task |
| `example/agc_histserv_vs_futures.py` | AGC subset: hq+histserv vs FuturesExecutor, histogram equality check |
| `example/ttbar_analysis_pipeline.ipynb` | Full AGC ttbar notebook wired for hq (`USE_HQ=True`, optional `USE_HISTSERV`) |
