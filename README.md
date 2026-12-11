# rpar

Rayon-style data parallelism and persistent thread pool for Ryn.

## Modules
- `rpar::par` — `for_range`, `for_chunks`, `join`, `map_i64`, `map_f64`, `reduce_i64`, `reduce_f64`
- `rpar::pool` — `ThreadPool::auto()`, `ThreadPool::new(threads)`, `pool.for_range(...)`, `pool.for_chunks(...)`, `pool.shutdown()`
