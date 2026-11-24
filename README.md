# cpu-sim

A cycle-accurate CPU + memory simulator built as a learning milestone in
computer architecture. Immediate target: **RV32I (RISC-V 32-bit integer)**
as a clean on-ramp to the ultimate goal of working with **ARM ISA**.

**Collaboration model:** Claude implements source code and tests. I review,
direct goals, and validate correctness.

---

## Project status: wrapped up

As of 2026-11-24 this project is **wrapped up**. Roadmap stages 1–7
are done and verified (the pipeline, hazard handling, Spike
diff-testing, performance mode, L1 and L2 caches, instruction prefetch,
and the branch predictor). Stages 7b onward (gshare, TLB, out-of-order,
multithreading, OS support, ARM) are **not started** and are recorded in
the [Roadmap](#roadmap) as possible future work, not as work in flight.
Nothing is half-built: every feature in the tree is wired in, tested,
and documented.

### Architecture at a glance

![cpu-sim architecture](docs/architecture.svg)

- **A 5-stage in-order pipeline** (IF, ID, EX, MEM, WB) with a
  **ForwardUnit** (three bypass paths) and a **HazardUnit** (load-use
  stall).
- **A two-phase clock protocol.** Every stage splits into `evaluate()`
  (combinational: reads latches, writes shadow state) and `latch()`
  (the rising edge: commits, stalls, or flushes). All `evaluate()` calls
  run before any `latch()` call, so stage order never matters. This is
  what makes the model cycle-accurate rather than a functional
  step-through.
- **Two stalls that never overlap.** A D-cache miss freezes IF/ID/EX
  while WB drains. An I-cache miss holds the PC and bubbles IF/ID while
  the rest of the pipeline drains. A MEM stall always wins.
- **An optional memory hierarchy.** Every level implements `IMemory`:
  a set-associative tree-PLRU L1 I-cache (with next-line prefetch) and
  D-cache, an optional shared `UnifiedL2` with one arbitrated port per
  L1, and `FlatMem` behind them. Data is functional and timing is an
  overlay, so cache configuration can change cycle counts but never
  results.
- **An optional BTB + bimodal branch predictor.** It predicts in IF and
  is trained and resolved in EX.
- **A swappable ISA layer.** Only `isa/rv32i/` knows RV32I. `uarch/` and
  `memory/` are ISA-agnostic, so `isa/arm/` could slot in later.

Details: [Architecture](docs/architecture.md),
[Memory Model](docs/memory-model.md),
[Hazard Detection & Forwarding](docs/hazard-forwarding.md),
[Branch Prediction](docs/branch-prediction.md).

### How correctness is tested

There are three independent layers, each catching a different class of
bug.

| Layer | What it checks | How to run |
|-------|----------------|------------|
| **Unit and integration tests** (GoogleTest, 233 cases) | Each component alone (decoder, ALU, regfile, caches, PLRU, predictor, L2, each stage) plus whole-`Core` pipeline and trace behavior | `cd build && ctest` |
| **rv32ui conformance** (the official riscv-tests suite, vendored, 40 of 42 tests) | Every RV32I instruction's corner cases, sign extension, `x0` handling, and forwarding at 0, 1 and 2 nops of spacing | `tools/run_isa_tests.sh` (also a `ctest` entry) |
| **Spike diff-test** (5 C benchmarks) | Every committed instruction, register write, memory write and PC, against the reference simulator | `tools/spike_diff.sh <elf>` |

The last two layers need `spike` and `riscv64-unknown-elf-gcc` on
`PATH`. CMake skips the `rv32ui` test and the benchmarks without them.
The gtest layer builds anywhere.

#### The Spike test

[Spike](https://github.com/riscv-software-src/riscv-isa-sim) is the
official RISC-V reference simulator. It is the oracle: if our commit
trace matches Spike's for the same program, our pipeline did what the
ISA says.

1. `Tracer` writes a commit log in exactly Spike's `--log-commits`
   format, one line per retired instruction (PC, instruction word,
   register write, memory access).
2. `tools/spike_diff.sh` runs the same ELF through `bench_run` and
   through `spike --isa=rv32i --log-commits`.
3. Both logs are filtered to the program's own memory (PC at or above
   `0x80000000`, which drops Spike's boot ROM) and the trailing `ebreak`
   is stripped, because Spike exits on the `tohost` store one
   instruction before we commit it.
4. The logs are `diff`ed line for line. Any difference prints a diff and
   fails, and a match prints `PASS`.

Because timing is an overlay on a functional memory, **every
performance configuration must produce the identical trace**.
`BENCH_FLAGS` passes the knobs through, so the same check covers the
caches, prefetch, L2 and predictor:

```sh
tools/spike_diff.sh build/bubble_sort.elf build
BENCH_FLAGS="--l2 --dcache --icache --iprefetch --bpred --mem-latency=20" \
    tools/spike_diff.sh build/matmul.elf build
```

At wrap-up, the full `ctest` run passes (234 of 234, including the
rv32ui suite). Separately, all five benchmarks (`bubble_sort`, `crc32`,
`fibonacci`, `matmul`, `sieve`) match Spike under three configurations:
the default, `--bpred`, and the full stack above.

#### Known gaps

- `fence_i` and `ma_data` are excluded from the rv32ui suite. `fence_i`
  needs Zifencei, which isn't modeled. `ma_data` needs trap handling,
  and there is no usable Spike reference for it in our CSR-free
  environment. See [tests/isa/README.md](tests/isa/README.md).
- There are no CSRs, traps or privilege modes. Illegal instructions
  halt the core.
- The benchmarks' working sets fit in 2 KiB, so the L2 and the larger
  cache configurations show little win on them until the caches are
  shrunk. [report.md](report.md) shows this.
- Stall causes (load-use, cache miss, fetch stall) aren't broken out
  within a single run. They're isolated by comparing runs across
  configurations.

---

## Documentation

- [Architecture](docs/architecture.md) — pipeline design, two-phase clock protocol, stalls, file map (diagram: [architecture.svg](docs/architecture.svg))
- [Hazard Detection & Forwarding](docs/hazard-forwarding.md) — ForwardUnit, HazardUnit, load-use stall
- [Simulation](docs/simulation.md) — Core API, Tracer, Spike diff-testing workflow
- [Memory Model](docs/memory-model.md) — functional/timing split, ready()/tick(), D-/I-cache (associativity, write-back), future revisions
- [Branch Prediction](docs/branch-prediction.md) — BTB + bimodal, and the gshare upgrade path
- [Implementation Notes](docs/implementation-notes.md) — design decisions and the tradeoffs behind them
- [Performance Report](report.md) — cycles/IPC per memory configuration

---

## Quick Start

```sh
cmake -S . -B build
cmake --build build -j$(nproc)
cd build && ctest --output-on-failure
```

All tests should pass. To run a specific suite:

```sh
./build/core_test --gtest_filter=Core.*
./build/trace_test --gtest_filter=Trace.*
```

---

## Roadmap

| Stage | Feature | Status |
|-------|---------|--------|
| 1 | 5-stage in-order pipeline (IF → ID → EX → MEM → WB) | Done ✅ |
| 2 | Hazard unit — load-use stall + forwarding | Done ✅ |
| 3 | Full pipeline integration + simulation loop | Done ✅ |
| 4 | Spike diff-testing against commit trace | Done ✅ |
| 4b | Performance mode — `SimConfig` latency knobs + `SimStats` report | Done ✅ |
| 5 | L1 D-cache — direct-mapped, write-allocate, timing overlay | Done ✅ |
| 5b | L1 caches — set-associative (tree-PLRU) + write-back timing, I-cache with front-end stall | Done ✅ |
| 5c | Instruction prefetch (next-line + overlapped engine) | Done ✅ |
| 6 | L2 unified cache — shared by both L1s, arbitrated ports | Done ✅ |
| 7 | Branch predictor — BTB + bimodal (2-bit) | Done ✅ |
| 7b | gshare upgrade (global history) | Not started |
| 8 | TLB + virtual memory | Not started |
| 9 | Tomasulo + ROB (out-of-order execution) | Not started |
| 10 | Fine-grained multithreading | Not started |
| 11 | OS support (context switch, syscall handling) | Not started |
| 12 | ARM ISA (`isa/arm/`) | Future |

### Performance mode (Stage 4b)

The simulator supports a **performance mode** alongside correctness mode:

**Correctness mode** — commit trace compared against Spike (`--log-commits`).
Validates register values, memory writes, and PC sequencing instruction by
instruction. (See [Simulation](docs/simulation.md).)

**Performance mode** — counts cycles and reports where they were spent.
Component latencies and cache/predictor geometry are configured in
`SimConfig` before the run (memory latency, D-/I-cache size + ways, L2
size + latency, BTB/BHT entries). `SimStats` is a passive probe attached to EX that
counts branch outcomes (correct vs. mispredicted); `bench_run` prints
cycles, IPC, and branch accuracy at the end. Stall-cause cycle counts
(load-use vs. cache-miss vs. fetch-stall) aren't broken out inside a
single run yet — today they're isolated by comparing separate runs
across configs, as in [Performance Report](report.md).
