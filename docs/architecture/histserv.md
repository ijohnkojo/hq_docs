# HistServ: optional remote histogram transport

Histograms are the heavy part of a coffea accumulator. By default hq returns
them as pickles on the shared filesystem ([results.md](results.md)). With
[histserv](https://github.com/scikit-hep/histserv) enabled, workers stream
**pre-binned fills** to a gRPC histogram server and the client snapshots the
merged result once at the end.

This is **opt-in**. Flag off is the default path: workers return `hist_dict`,
the client merges with `coffea.processor.accumulate`.

Code: `src/hq/histserv.py`. Install the extra with `pip install 'hq[histserv]'`
(or `pip install histserv` in the same env as client and workers).

```mermaid
flowchart LR
  notebook -->|"init once"| histserv[HistServ gRPC]
  notebook --> runner[coffea Runner]
  runner --> chq[CoffeaHQExecutor]
  chq --> workers[hq workers]
  workers -->|"fill_many + unique_id"| histserv
  workers -->|"tiny nevents result"| sharedFS[shared FS]
  histserv -->|"snapshot"| notebook
```

## Why

- Workers stop shipping tens-of-MB histogram pickles per chunk.
- Merging happens incrementally on the server (constant client memory).
- Fills are idempotent: a `unique_id` per chunk so a later retry cannot
  double-count.

Tiny leftover results (`nevents`) still travel the shared-filesystem path.
`CoffeaHQExecutor` is unchanged — coffea never sees histograms. The
**processor** must cooperate (accept remote handles and flush at the end).

## How to use it

```python
from hq.histserv import init_remote_hists, make_buffered, flush_buffered, snapshot_hists

# once, on the client
remote_hists = init_remote_hists(templates, address="localhost:50051")

# inside each task / processor.process()
buffered = make_buffered(remote_hists)
buffered["4j1b"].fill(observable=..., process=..., variation=..., weight=...)
flush_buffered(buffered, unique_id=chunk_id)   # one RPC per hist

# after all tasks finished
hist_dict = snapshot_hists(remote_hists)
```

`BufferedRemoteHist.fill` matches `hist.Hist.fill`, so existing fill call
sites do not change. Nothing is sent until `flush()` — a task that raises
mid-processing therefore fills nothing.

For coffea chunks, a stable `unique_id` is
`(events.metadata["fileuuid"], entrystart, entrystop)`. A duplicate id is
treated as already filled (idempotent retry).

In the AGC notebook, set `USE_HISTSERV = True` and
`HISTSERV_ADDRESS = "localhost:50051"`. The processor takes
`remote_hists=...`; after `Runner` finishes, snapshot into
`all_histograms["hist_dict"]` so plot / cabinetry cells keep the same
structure. Flag off is byte-for-byte the default path.

## Deployment

One extra process next to Redis and the Bun server:

```shell
histserv --port 50051
```

Workers need `histserv` (and `grpcio`) installed — the pickle ships a
`RemoteHist` handle, not the package. `RemoteHist` is pickle-safe: the gRPC
channel is dropped on pickle and reopened lazily on the worker.

**gRPC is unencrypted.** Tokens scope access; they do not encrypt the wire.
Keep histserv on the same trusted network segment as Redis, not the public
boundary. hq's TLS ([ADR 0003](../adr/0003-tls-self-signed-certs.md)) covers
only the HTTP facade.

Histserv self-prunes idle histograms (default 24 h). Snapshot with
`delete_from_server=True` if you want them gone immediately.

If histserv dies mid-run, fills fail and hq surfaces the task error.

## Supported histogram types

Must match what histserv accepts:

- Axes: `Regular` without transforms, `Boolean`, `Variable`, `Integer`,
  `IntCategory`, `StrCategory`
- Storage: `Double`, `Int64`, `AtomicInt64`, `Weight`, `Unlimited`
- Growable `IntCategory` / `StrCategory` are **chunk keys** and must be
  filled as scalars (`process=` / `variation=` in the AGC processor already
  are)

Unsupported: transformed Regular axes, Mean / WeightedMean storage.
Categorical overflow bins are not preserved across `to_hist()`. Index
histograms by **axis name** after a snapshot — axis order may differ from
the local template.

## Working examples

- `example/histserv_hq_smoke.py` — ship a `RemoteHist` through an hq task,
  fill on the worker, snapshot on the client
- `example/agc_histserv_vs_futures.py` — AGC subset, local hists vs
  hq+histserv, asserts nominal histograms match
- `example/ttbar_analysis_pipeline.ipynb` — `USE_HISTSERV` flag (default off)

## Related

- [Results](results.md) — the shared-FS path this option replaces for histograms
- [CoffeaHQExecutor](coffea-executor.md)
- [Configuration](../ops/configuration.md)
- [Deployment](../ops/deployment.md)
