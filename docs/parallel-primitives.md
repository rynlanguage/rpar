# Parallel Primitives (`rpar::par`)

One-shot parallel loops, fork-join, map, and reduce primitives.

## Functions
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
- `find_first_i64(count: u64, pred: PredI64Fn, ctx: *u8) -> i64` — smallest index with a nonzero predicate, or -1; workers stop once their next chunk cannot beat the best index found
- `find_first_i64_threads(threads: u32, count: u64, pred: PredI64Fn, ctx: *u8) -> i64`
- `find_first_f64(count: u64, pred: PredF64Fn, ctx: *u8) -> i64`
- `find_first_f64_threads(threads: u32, count: u64, pred: PredF64Fn, ctx: *u8) -> i64`
- `any_i64(count: u64, pred: PredI64Fn, ctx: *u8) -> bool` / `any_f64(...)` — early exit on the first hit
- `all_i64(count: u64, pred: PredI64Fn, ctx: *u8) -> bool` / `all_f64(...)` — early exit on the first miss
- `alloc_zero(count: u64, size: u64) -> *u8` / `free_mem(block: *u8)`

## Example (`map_i64` & `reduce_i64`)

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
