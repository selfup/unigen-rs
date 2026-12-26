# Reference Patterns in `unigen-rs`

Concrete examples of how `unigen-rs` applies Rust semantics to drive compact
memory layouts and LLVM optimization.

## 1. Ephemeral Struct -> 1-Byte Enum (`src/builder/core/quark.rs`, `proton.rs`, `neutron.rs`)

Domain logic lives on readable stack structs (`Quark`, `Proton`, `Neutron`),
while long-lived storage only holds 1-byte C-style enums (`ProtonData`,
`NeutronData`, 25 variants each = 1 byte):

- `StrongCharge::new`, `ElectricCharge::new`, `Quark::new`, `Quark::data`,
  `Proton::new`, and `ProtonData::new` are all `pub const fn`.
- `ProtonData::new` branches on `first_quark` first and matches
  `(second_quark, third_quark)` inside each arm.
- `Protons::new(count)` initializes `[ProtonData::Unknown; 118]` on the stack
  and populates `0..(count as usize)` with `ProtonData::new(Proton::new())`.
  Because `Proton::new()` is constant and `ProtonData::new` is `const fn`,
  LLVM can fold the entire chain to a single byte write per slot.

## 2. Padding Removal to Hit a Cache-Line Boundary (`src/builder/core.rs`)

Before narrowing counts from `u32` to `u8`:
- `Protons { count: u32, protons: [ProtonData; 118] }` = 4 + 118 + 2 padding = **124 bytes** (align 4)
- `Neutrons` = **124 bytes** (align 4)
- `Block` = **272 bytes**

After narrowing `electrons`, `Protons.count`, and `Neutrons.count` to `u8`:
- `Protons` = 1 + 118 = **119 bytes** (align 1, zero padding)
- `Neutrons` = 1 + 118 = **119 bytes** (align 1, zero padding)
- `Atom` = 1 + 119 + 119 = **239 bytes** (align 1)
- `Block` = `id(4) + x(4) + y(4) + z(4) + charge(1) + atom(239)` = **256 bytes** (align 4, exact 4 x 64-byte cache lines)

At `460^3` (97,336,000 blocks), those 16 saved bytes per `Block` recover ~1.5 GB
of RAM and keep every `Block` aligned cleanly across cache lines.

## 3. Parallel Allocation and Chunked Rayon Loops (`src/builder.rs`)

- `Blocks::initialize_universe`: uses `Vec::with_capacity(vec_size)` with
  `container.par_extend((0..total_size).into_par_iter().map(...))` and
  `#[inline] fn index_to_xyz(...)` to avoid nested serial loops.
- `Blocks::tick`: uses `universe.par_chunks_mut(CHUNK_SIZE)` (`CHUNK_SIZE = 128`)
  with `.for_each_init(rand::rng, ...)` so each Rayon worker initializes its
  RNG once and mutates contiguous blocks in a tight inner loop.
- `Blocks::atom_charge`: mirrors the same `par_chunks_mut(CHUNK_SIZE)` pattern
  with an `#[inline]` leaf helper (`calculate_charge`).
- `Blocks::particles`: runs independent `par_iter().map(...).sum()` scans inside
  `rayon::scope`.

## 4. Benchmarking Discipline (`benches/universe.rs`)

- Warms the Rayon pool and worker RNGs before timing.
- Prints `size_of::<Block>()` and total universe byte size on every run so layout
  regressions are immediately visible.
- Benchmarks each phase (`initialize`, `tick`, `particles`, `atom_charge`,
  `pipeline`) independently with `black_box` and `BatchSize::PerIteration` for
  mutating phases.
- Supports single-thread vs. multi-thread comparisons via `RAYON_NUM_THREADS=1`
  and larger memory-bound runs via `UNIGEN_BENCH_LARGE=1`.
