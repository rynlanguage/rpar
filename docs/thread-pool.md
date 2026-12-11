# Persistent Thread Pool (`rpar::pool`)

`ThreadPool` keeps worker threads alive across frames so repeated parallel dispatches avoid OS thread creation overhead.

## Methods
- `ThreadPool::auto() -> ThreadPool`
- `ThreadPool::new(threads: u32) -> ThreadPool`
- `pool.threads() -> u32`
- `pool.for_range(start: u64, end: u64, worker: par::RangeWorker, ctx: *u8)`
- `pool.for_chunks(total: u64, chunk_size: u64, worker: par::ChunkWorker, ctx: *u8)`
- `pool.shutdown()`

## Example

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
    echo results[4]

    tp.shutdown()
}
```
