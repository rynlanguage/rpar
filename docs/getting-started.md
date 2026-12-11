# Getting Started with rpar

`rpar` provides Rayon-style data parallelism and a reusable persistent `ThreadPool` for **Ryn**, built on `std::thread`, `std::sync`, and `std::system`.

## Installation

Add `rpar` to your `ryn.yaml`:

```yaml
dependencies:
  rpar: "0.1.3"
```

## Worker Callback ABI

All worker callbacks passed to `rpar` must be declared with `extern "C" fun(...)` so indirect calls across threads preserve the native C ABI:

- `RangeWorker = extern "C" fun(u64, *u8)`
- `ChunkWorker = extern "C" fun(u64, u64, *u8)`
- `TaskFn = extern "C" fun(*u8) -> *u8`
- `MapI64Fn = extern "C" fun(u64, *u8) -> i64`
- `MapF64Fn = extern "C" fun(u64, *u8) -> f64`
- `ReduceI64Fn = extern "C" fun(i64, i64) -> i64`
- `ReduceF64Fn = extern "C" fun(f64, f64) -> f64`

## Guides

- [Parallel Primitives (`rpar::par`)](docs/parallel-primitives.md)
- [Persistent Thread Pool (`rpar::pool`)](docs/thread-pool.md)
