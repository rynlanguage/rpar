# rpar

Rayon-style data parallelism and persistent thread pool library for **Ryn**.

Zero-GC, built directly on `std::thread`, `std::sync`, and `std::system`.

## Installation

Add `rpar` to your `ryn.yaml`:

```yaml
dependencies:
  rpar: "0.1.3"
```

## Modules

| Module | Summary |
| --- | --- |
| `rpar::par` | Fork-join and one-shot parallel primitives (`for_range`, `for_chunks`, `join`, `map_i64`, `map_f64`, `reduce_i64`, `reduce_f64`, `find_first_i64`/`f64`, `any_*`, `all_*` with early exit) |
| `rpar::pool` | Reusable persistent `ThreadPool` (`ThreadPool::auto()`, `ThreadPool::new(threads)`, `for_range`, `for_chunks`, `map_*`, `reduce_*`, `find_first_*`, `any_*`, `all_*`, `shutdown`) |

> **Important:** Worker callbacks passed to `rpar` (`RangeWorker`, `ChunkWorker`, `TaskFn`, `MapI64Fn`, `MapF64Fn`, `ReduceI64Fn`, `ReduceF64Fn`) must be declared with `extern "C" fun(...)` so they match the native C ABI across worker threads.

---

## Quick Start

### Persistent ThreadPool (`rpar::pool`)

Use `ThreadPool` in hot loops (such as chunk meshing, terrain generation, or physics) to avoid spawning OS threads every frame:

```ryn
use rpar::pool

#[repr(C)]
struct WorkCtx {
    out: *i64,
}

extern "C" fun square_item(i: u64, raw: *u8) {
    ctx := raw as *WorkCtx
    slot := ((ctx.out as u64) + i * 8) as *i64
    *slot = (i as i64) * (i as i64)
}

fun main() {
    mut tp := pool::ThreadPool::auto()
    mut results: [i64; 16] = [0; 16]
    mut ctx := WorkCtx { out: (&raw mut results[0]) as *i64 }

    tp.for_range(0 as u64, 16 as u64, square_item, (&raw mut ctx) as *u8)
    echo results[4]  // 16

    tp.shutdown()
}
```

### Parallel `map` & `reduce` (`rpar::par`)

```ryn
use rpar::par

extern "C" fun elem_square(i: u64, _ctx: *u8) -> i64 {
    return (i as i64) * (i as i64)
}

extern "C" fun sum_i64(a: i64, b: i64) -> i64 {
    return a + b
}

fun main() {
    squares := par::map_i64(10 as u64, elem_square, 0 as *u8)
    total := par::reduce_i64(10 as u64, elem_square, 0, sum_i64, 0 as *u8)
    echo "squares[3]={squares[3]}, total={total}"
}
```

### Parallel `join` (`rpar::par`)

Run two independent tasks concurrently and wait for both to finish:

```ryn
use rpar::par

extern "C" fun task_a(_ctx: *u8) -> *u8 {
    return 10 as *u8
}

extern "C" fun task_b(_ctx: *u8) -> *u8 {
    return 20 as *u8
}

fun main() {
    res := par::join(task_a, 0 as *u8, task_b, 0 as *u8)
    echo "a={res.a as u64}, b={res.b as u64}"
}
```

---

## API Reference

### Callback Types (`rpar::par`)
- `RangeWorker = extern "C" fun(u64, *u8)`
- `ChunkWorker = extern "C" fun(u64, u64, *u8)`
- `TaskFn = extern "C" fun(*u8) -> *u8`
- `MapI64Fn = extern "C" fun(u64, *u8) -> i64`
- `MapF64Fn = extern "C" fun(u64, *u8) -> f64`
- `ReduceI64Fn = extern "C" fun(i64, i64) -> i64`
- `ReduceF64Fn = extern "C" fun(f64, f64) -> f64`
- `PredI64Fn = extern "C" fun(u64, *u8) -> i64` (nonzero is true)
- `PredF64Fn = extern "C" fun(u64, *u8) -> i64` (nonzero is true)

### `rpar::par`
- `default_threads() -> u32`
- `for_range(start: u64, end: u64, worker: RangeWorker, ctx: *u8)`
- `for_range_threads(threads: u32, start: u64, end: u64, worker: RangeWorker, ctx: *u8)`
- `for_chunks(total: u64, chunk_size: u64, worker: ChunkWorker, ctx: *u8)`
- `for_chunks_threads(threads: u32, total: u64, chunk_size: u64, worker: ChunkWorker, ctx: *u8)`
- `join(fn_a: TaskFn, ctx_a: *u8, fn_b: TaskFn, ctx_b: *u8) -> JoinPair`
- `map_i64(count: u64, mapper: MapI64Fn, ctx: *u8) -> Vec<i64>`
- `map_i64_threads(threads: u32, count: u64, mapper: MapI64Fn, ctx: *u8) -> Vec<i64>`
- `map_f64(count: u64, mapper: MapF64Fn, ctx: *u8) -> Vec<f64>`
- `map_f64_threads(threads: u32, count: u64, mapper: MapF64Fn, ctx: *u8) -> Vec<f64>`
- `reduce_i64(count: u64, mapper: MapI64Fn, identity: i64, reducer: ReduceI64Fn, ctx: *u8) -> i64`
- `reduce_i64_threads(threads: u32, count: u64, mapper: MapI64Fn, identity: i64, reducer: ReduceI64Fn, ctx: *u8) -> i64`
- `reduce_f64(count: u64, mapper: MapF64Fn, identity: f64, reducer: ReduceF64Fn, ctx: *u8) -> f64`
- `reduce_f64_threads(threads: u32, count: u64, mapper: MapF64Fn, identity: f64, reducer: ReduceF64Fn, ctx: *u8) -> f64`
- `find_first_i64(count: u64, pred: PredI64Fn, ctx: *u8) -> i64` (smallest matching index, or -1; stops early)
- `find_first_i64_threads(threads: u32, count: u64, pred: PredI64Fn, ctx: *u8) -> i64`
- `find_first_f64(count: u64, pred: PredF64Fn, ctx: *u8) -> i64`
- `find_first_f64_threads(threads: u32, count: u64, pred: PredF64Fn, ctx: *u8) -> i64`
- `any_i64(count: u64, pred: PredI64Fn, ctx: *u8) -> bool` / `any_f64(...)`
- `all_i64(count: u64, pred: PredI64Fn, ctx: *u8) -> bool` / `all_f64(...)`
- `alloc_zero(count: u64, size: u64) -> *u8` / `free_mem(block: *u8)`

### `rpar::pool`
- `ThreadPool::auto() -> ThreadPool`
- `ThreadPool::new(threads: u32) -> ThreadPool`
- `pool.threads() -> u32`
- `pool.for_range(start: u64, end: u64, worker: par::RangeWorker, ctx: *u8)`
- `pool.for_chunks(total: u64, chunk_size: u64, worker: par::ChunkWorker, ctx: *u8)`
- `pool.map_i64(count: u64, mapper: par::MapI64Fn, ctx: *u8) -> Vec<i64>` / `pool.map_f64(...)`
- `pool.reduce_i64(count: u64, mapper: par::MapI64Fn, identity: i64, reducer: par::ReduceI64Fn, ctx: *u8) -> i64` / `pool.reduce_f64(...)` (deterministic: chunk partials fold in chunk order)
- `pool.find_first_i64(count: u64, pred: par::PredI64Fn, ctx: *u8) -> i64` / `pool.find_first_f64(...)`
- `pool.any_i64(...)` / `pool.any_f64(...)` / `pool.all_i64(...)` / `pool.all_f64(...)`
- `pool.shutdown()`

## Documentation

- [Getting Started](docs/getting-started.md)
- [Parallel Primitives (`rpar::par`)](docs/parallel-primitives.md)
- [Persistent Thread Pool (`rpar::pool`)](docs/thread-pool.md)

## License

Licensed under the [Mozilla Public License 2.0 (MPL-2.0)](LICENSE).
