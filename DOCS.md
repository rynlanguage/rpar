# rpar Documentation

Full reference and guides for **rpar** (`0.2.0`) — Rayon-style data parallelism and persistent thread pool for Ryn.

## Guides
- [Getting Started](docs/getting-started.md)
- [Parallel Primitives (`rpar::par`)](docs/parallel-primitives.md)
- [Persistent Thread Pool (`rpar::pool`)](docs/thread-pool.md)

## Quick Overview
- `rpar::par` — `for_range`, `for_chunks`, `join`, `map_i64`, `map_f64`, `reduce_i64`, `reduce_f64`, `find_first_i64`/`f64`, `any_*`, `all_*`
- `rpar::pool` — `ThreadPool::auto()`, `ThreadPool::new(threads)`, `for_range`, `for_chunks`, `map_*`, `reduce_*`, `find_first_*`, `any_*`, `all_*`, `shutdown`

All worker callbacks (`RangeWorker`, `ChunkWorker`, `TaskFn`, `MapI64Fn`, `MapF64Fn`, `ReduceI64Fn`, `ReduceF64Fn`, `PredI64Fn`, `PredF64Fn`) must use `extern "C" fun(...)`.
