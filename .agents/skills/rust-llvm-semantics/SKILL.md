---
name: rust-llvm-semantics
description: >-
  Optimize Rust data layouts, enum encodings, pure const constructors, and
  Rayon parallelism to push LLVM toward compact memory layouts, constant
  folding, and cache-friendly codegen. Use when optimizing hot Rust paths,
  shrinking memory footprints, refactoring structs/enums for throughput, or
  benchmarking performance changes in unigen-rs or similar data-oriented Rust
  codebases.
---

# Pushing LLVM Through Rust Semantics

Use Rust's type system to hand LLVM exact sizes, static bounds, zero
indirection, and pure value transformations. When processing millions or
billions of items, memory layout and bandwidth usually dominate raw compute.

## Core Principles

### 1. Keep Hot Data Flat, Contiguous, and `Copy`

- Prefer a single `Vec<T>` of fixed-size `Copy` structs over nested `Vec`s,
  `Box`es, `String`s, or trait objects.
- Avoid heap allocations and drop glue inside per-element structs. Fixed arrays
  (`[T; N]`) inside a flat `Vec` keep memory linear for hardware prefetchers.
- Never trade away static type safety for raw integers when an enum gives the
  same byte size.

### 2. Pack Finite State into 1-Byte C-Style Enums

- Any data-less (C-style) enum with up to 256 variants is **1 byte**
  (`size_of == 1`, `align_of == 1`).
- Combine small finite properties into one enum (the Cartesian product of valid
  states) instead of storing multiple fields or structs of enums.
- Keep rich domain structs for construction and business logic on the stack,
  infer the 1-byte enum via an exhaustive `match`, and drop the temporary
  struct immediately. When the constructor and match are pure, LLVM can fold
  away the intermediate struct entirely.
- Stop combining properties once the variant count approaches 256 (variant 257
  doubles the size to 2 bytes) or the match becomes unmaintainable.

### 3. Eliminate Padding and Align to Cache Lines

- Narrow integer fields to the smallest type their domain requires (`u8` for
  `0..118`, `i8` for `-1..=1`), not `u32` or `usize`.
- Narrowing a `u32` count next to a `[u8; N]` array removes both the extra
  integer bytes and trailing alignment padding.
- Track `std::mem::size_of::<T>()` and `std::mem::align_of::<T>()` after every
  struct edit. Aim for clean multiples of 64-byte cache lines (for example,
  `Block` in `unigen-rs` dropped from 272 bytes to an exact 256 bytes).

### 4. Help LLVM Fold with `const fn`, Nested Matches, and Tested `#[inline]`

- Mark pure constructors and enum-inference helpers `const fn`. Purity guarantees
  no hidden allocation or side effects and helps LLVM collapse constant paths
  into immediates or jump tables.
- Break wide multi-element tuple matches into nested `match` blocks (branch on
  the first discriminant, then match the remaining tuple) to keep decision trees
  tight and readable.
- Treat `#[inline]` as an experiment, not a reflex. Benchmark with and without
  each annotation and keep only the ones that measurably improve throughput.

### 5. Parallelize for Bandwidth, Not Scheduler Overhead

- **Parallel initialization**: Pre-allocate once with `Vec::with_capacity(n)`
  and fill via `par_extend((0..n).into_par_iter().map(...))`, deriving
  coordinates directly from the flat index instead of nested serial loops.
- **Chunked mutation**: Use `par_chunks_mut(CHUNK_SIZE)` (typically 64 to 256
  elements, tuned to cache lines) so each Rayon task runs a tight sequential
  inner loop LLVM can optimize cleanly.
- **Per-worker state**: Initialize thread-local state (like RNGs) once per
  worker with `.for_each_init(rand::rng, ...)` instead of per element.
- **Independent scans**: Use `rayon::scope` for independent read-only passes
  when appropriate, and test pass fusion whenever memory bandwidth is the
  bottleneck.

## Optimization Workflow

Follow this loop for every optimization pass. Do not stack unmeasured changes.

1. **Measure the baseline**:
   Check struct sizes and save a Criterion baseline on the target machine:
   ```sh
   cargo bench --locked --bench universe -- --save-baseline before
   ```
   Record CPU, `rustc -Vv`, and worker count. Remember small sizes highlight
   scheduling overhead; test larger sizes (`UNIGEN_BENCH_LARGE=1` or
   `./scripts/generate.sh <size>`) for memory-bandwidth changes.

2. **Make one focused change**:
   Target one lever at a time: field narrowing, enum packing, `const fn` /
   match structure, chunk size, pass fusion, or an `#[inline]` test.

3. **Verify correctness**:
   ```sh
   cargo fmt --all -- --check
   ./scripts/test.sh
   ```
   Add or update unit tests covering any new enum variant, boundary value, or
   coordinate/charge calculation.

4. **Compare against the baseline**:
   ```sh
   cargo bench --locked --bench universe -- --baseline before
   ```
   Keep changes only if they improve (or preserve while simplifying) size,
   throughput, or clarity. Revert speculative `#[inline]` hints or micro-tweaks
   that do not move the needle.

5. **Run full CI checks before finishing**:
   ```sh
   ./scripts/ci.sh
   ```

## Reference Examples

Read [references/unigen-patterns.md](./references/unigen-patterns.md) for
concrete examples from `unigen-rs` showing each pattern in practice.
