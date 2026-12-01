# Introduction to Go Optimization

## Overview

The Go compiler is one of the core tools of the Go programming language (also referred to as Golang), and is responsible for converting readable Go source code into machine code that can be executed by a computer. It is known for its high efficiency, simplicity, and high integration.

openEuler provides two versions, based on Go 1.24.6 and Go 1.26.4. The "1.24.6" and "1.26.4" columns in the following table indicate whether each version supports a feature (√: supported; —: not supported). For features whose options differ between the two versions, the usage description covers each version separately.

## New Features

| No. | Feature | Description | How to Use | 1.24.6 | 1.26.4 |
| ---- | ------- | ----------- | ---------- | ------ | ------ |
| 1  | hashmap hash-match false-positive elimination | Eliminates false positives in the short-hash fast match of hashmap. | GOARM64=v8.5,intrinsicmatchh2 | √ | √ |
| 2  | hashtriemap tree structure optimization | Increases the number of child nodes of hashtriemap to reduce the tree height. | GOEXPERIMENT=widetrie | √ | √ |
| 3  | crc32c optimization | Optimizes the ARM64 crc32c assembly: 1.24.6 uses multi-way parallel CRC32CX + loop unrolling, enabled automatically at runtime via cpu.ARM64.HasCRC32; 1.26.4 uses six parallel CRC32CX streams for inputs of 1024 bytes or more. | 1.24.6: enabled by default; 1.26.4: GOEXPERIMENT=crc32copt | √ | √ |
| 4  | Step function optimization | Optimizes the implementation of the step function. | GOEXPERIMENT=stepopt | √ | √ |
| 5  | Revert hash-value copy | Reverts an upstream change that degrades map performance. | GOEXPERIMENT=revertcopyhashkeys | √ | √ |
| 6  | SSA compare-pattern optimization | Adds SSA rewrite and compare-instruction pattern rules. | -gcflags="all=-aggressivepatterns" | √ | — |
| 7  | pprof PMU/BRBE sampling support | Adds PMU hardware-event sampling and BRBE branch tracing in pprof. | API/HTTP (see usage) | √ | √ |
| 8  | forceinline optimization | Forces inlining of subfunctions such as mallocgc. | -gcflags="all=-d forceinline=1" | √ | √ |
| 9  | pagesize optimization | Increases the Go heap allocation page size to 16K. | GOEXPERIMENT=pageshift14 | √ | √ |
| 10 | Span zero-clear on first use | Clears the whole span at once when the span is first used. | GOEXPERIMENT=clearspan | √ | √ |
| 11 | tinysize adjustment | Increases the tiny allocation unit from 16 to 32 bytes. | GOEXPERIMENT=tinysize | √ | √ |
| 12 | Configurable GC background CPU utilization | Makes the GC background target CPU utilization configurable (GOGCRATIO/100, default 25). | GOGCRATIO=25 | √ | √ |
| 13 | reflect read-lock fast path | Takes a read-lock fast path on reflect.FuncOf cache hits. | GOEXPERIMENT=reflectrwlock | √ | √ |
| 14 | Conditional-compare instruction optimization | Converts nested conditional branches into CCMP/CCMN instructions. | -gcflags="all=-ccmp_gen" | √ | √ |
| 15 | Enhanced LoopRotate optimization | Enhances loop rotation, keeping nested loops in place. | -gcflags="all=-aggressivelooprotate" | √ | — |
| 16 | atomic optimization | Replaces the DMB barrier with an atomic operation to update freeIndexForScan. | GOEXPERIMENT=atomicvar | √ | √ |
| 17 | malloc prefetch optimization | Inserts a prefetch operation in the mallocgc fast path. | GOEXPERIMENT=prefetchmalloc | √ | √ |
| 18 | SVE instruction support | The assembler adds SVE register parsing and instruction encoding; runtime use is decided by cpu.ARM64.HasSVE. | Enabled by default (assembler) | √ | √ |
| 19 | []byte(string([]byte)) optimization | Converts []byte(string([]byte)) to makeslicecopy to reduce memory allocation. | -gcflags="all=-bytesstringbytesopt" | √ | √ |
| 20 | Optimizing the number of span pages | Increases the number of pages in a span on Kunpeng. | GOARM64=v8.2,kpmemopt | √ | — |
| 21 | malloc optimization parameter printing | Prints malloc optimization parameters (pageSize, etc.) for diagnosis. | GOEXPERIMENT=mallocoptprint | √ | — |
| 22 | Enhanced DSE optimization | Extends the scenarios covered by dead store elimination. | -gcflags="all=-aggressivedse" | √ | — |
| 23 | memmove optimization | Optimizes memory copy with address alignment, 128-bit vector instructions, and loop unrolling. | GOEXPERIMENT=memmoveopt | √ | √ |
| 24 | PGO multi-level inlining | PGO inlining decides by the hotness of actual edges in the inline chain, capturing nested-call inlining benefits. | -gcflags="all=-d pgoinline=2" (requires -pgo) | √ | √ |
| 25 | memmove range prefetch optimization | Enables the RPRFM range-prefetch instruction on top of the memmove optimization. | GOEXPERIMENT=memmoveopt GOARM64=v8.9,rprfm | √ | √ |
| 26 | ARM64 LDP/STP instruction optimization | Merges consecutive LDR/STR into LDP/STP instructions. | -gcflags="all=-d aarch64ldst=all" | √ | √ |
| 27 | Basic-block branch-prediction reordering | Reorders basic blocks based on branch-prediction information. | -gcflags="all=-d blockpredict=2" | √ | √ |
| 28 | RCpc feature enablement | Enables LDAPR-series instructions for load-acquire scenarios. | GOARM64=v8.3,rcpc | √ | √ |
| 29 | Enhanced Prove optimization | Strengthens bound-check proving to eliminate more bound checks. | -gcflags="all=-aggressiveprove" | √ | √ |
| 30 | bytealg assembly ABI switch | Switches bytealg assembly from ABI0 to the ABIInternal convention. | GOARM64=v8.2,abiinternal | √ | — |
| 31 | Function alignment | Sets the function alignment in bytes to optimize icache alignment. | -ldflags="all=-funcalign=32" | √ | √ |
| 32 | llvm-bolt binary layout optimization support | Reorders the function and basic-block layout of Go binaries with a Golang-capable llvm-bolt, based on perf profiles. | -mappingsymbol -gcflags="all=-d=go119usejumptables=0" (see usage) | √ | √ |
| 33 | LSE atomics disabling | Disables LSE atomic instructions and implements atomic operations with LDAXR/STLXR loops. | GOARM64=v8.1,nolse | √ | √ |
| 34 | base64 SIMD optimization | Uses NEON vector instructions for encoding/base64 encoding and decoding on ARM64. | -gcflags="all=-base64simd" | √ | √ |
| 35 | Small-size memequal optimization | Restructures the ARM64 memequal to speed up memory comparisons of 16-127 bytes. | GOEXPERIMENT=memequalopt | — | √ |
| 36 | Hot loop alignment | Aligns PGO-hot loop headers to the 32-byte instruction-fetch window. | GOEXPERIMENT=alignhotloop (requires -pgo) | — | √ |
| 37 | Fetch-group alignment | Pads hot loops with NOPs so that dependent instruction pairs after a call do not straddle a 32-byte fetch group. | GOEXPERIMENT=fetchgroupalign | — | √ |
| 38 | PGO devirtualization through inlining | Replays PGO devirtualization on inlined function bodies so that the devirtualization is not lost after inlining. | GOEXPERIMENT=pgodevirtinline (requires -pgo) | — | √ |
| 39 | Green Tea GC 16-byte object scan optimization | Provides a dedicated sparse scan path for 16-byte objects. | GOEXPERIMENT=greentea16b | — | √ |
| 40 | Green Tea GC NEON span scan routing | Chooses between the scalar loop and the NEON scan kernel by size class and mark density. | GOEXPERIMENT=greentearoute | — | √ |
| 41 | Green Tea GC mark prefetch | Prefetches the objects and span metadata to be scanned during Green Tea marking. | GOEXPERIMENT=greenteaprefetch | — | √ |

## Feature Usage Description

### hashmap Hash-Match False-Positive Elimination Optimization

In hashmap, a lookup consists of two steps: short-hash match and key match, and the key match is performed only when the short-hash match succeeds. In the current open-source code, the short-hash match has a 1/128 probability of producing a false positive (returns true when it should return false). This does not cause a correctness error, but increases the number of full key comparisons. This optimization rewrites the short-hash match algorithm at the instruction level, completely eliminating false positives and improving hashmap performance.

```bash
# Perform service compilation or a singleton test.
GOARM64="v8.5,intrinsicmatchh2" GOMAXPROCS=1 go test -bench=.
```

### hashtriemap Tree Structure Optimization

In sync.hashtriemap, increasing the number of child nodes per node (from a 16-ary tree to a 128-ary tree) effectively reduces the tree height and the number of iterations when inserting, deleting, querying, or updating data.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="widetrie" GOMAXPROCS=1 go test -bench=HashTrieMap -v -run=^$ ./internal/sync
```

### crc32c Optimization

Optimizes the crc32c (Castagnoli polynomial) assembly implementation for the ARM64 platform to improve the CRC32C checksum throughput of large data blocks. The implementation and option differ between the two versions:

- Go 1.24.6: uses multi-way parallel CRC32CX instructions together with loop unrolling. This optimization is enabled by default and requires no compile options or environment variables; whether it is used is decided at runtime by cpu.ARM64.HasCRC32, and it falls back automatically on platforms without the CRC32 instruction.
- Go 1.26.4: enabled with GOEXPERIMENT=crc32copt. For inputs of 1024 bytes or more, each 1024-byte block is split into six independent CRC32C streams so that the CRC32CX instructions of different streams can overlap, and the partial results are combined with PMULL. Without the option, the generated code is the same as in the community version.

```bash
# Go 1.24.6: no special options needed; crc32c optimization is enabled by default.
GOMAXPROCS=1 go test -bench=BenchmarkCRC32 -v -run=^$ hash/crc32

# Go 1.26.4: enable it with GOEXPERIMENT.
GOEXPERIMENT="crc32copt" GOMAXPROCS=1 go test -bench=CRC32/poly=Castagnoli -v -run=^$ hash/crc32
```

### Optimizing the step Function

The `readvarint` function is executed one or two times within a loop in the step function in most cases (accounting for more than 99.9%). The one-iteration loop and two-iteration loop are discussed separately and optimized using the Load Pair (LDP) instructions.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="stepopt" GOMAXPROCS=1 go test -bench=BenchmarkMalloc -v -run=^$ runtime/
```

### Revert Hash-Value Copy

Reverts an upstream change that "copies the hash value of the key instead of the key itself". This change introduces performance degradation in some scenarios; reverting it restores the original map implementation performance.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="revertcopyhashkeys" GOMAXPROCS=1 go test -bench=BenchmarkMapAccess -v -run=^$ runtime/
```

### SSA Compare-Pattern Optimization

Adds rewrite and pattern-matching rules at the SSA level, such as comparison with zero and slice-bound patterns (SUB/SUBconst, NEG(SUB)).

Supported only in Go 1.24.6.

```bash
# Perform service compilation.
go build -gcflags="all=-aggressivepatterns" .
```

### pprof PMU/BRBE Sampling Support

Adds support in pprof for PMU (Performance Monitoring Unit) hardware-event sampling and BRBE (Branch Record Buffer Extension) branch tracing. Profiling can be driven by CPU hardware events (such as cycles, cache-miss, etc.), and branch records can be collected for hotspot analysis. Both an API and an HTTP interface are provided.

```go
// API: start a PMU profile by hardware event (event, sampling frequency, BRBE on/off).
import "runtime/pprof"

// pprof.StartPMUProfile(w, *PMUAttr)
// ... pprof.StopPMUProfile() when finished
```

```bash
# HTTP (with import _ "net/http/pprof" in the program): collect by PMU event + BRBE branch tracing.
go tool pprof "http://localhost:6060/debug/pprof/profile?event=<event>&freq=<freq>&brbe=true&seconds=30"
```

### forceinline Optimization

Forces inlining of subfunctions such as mallocgc, eliminating function call overhead on hot paths.

```bash
# Perform service compilation.
go build -gcflags="all=-d forceinline=1" .
```

### pagesize Optimization

Increases the page size of Go heap memory allocation to 16K, improving allocation locality. Go 1.26.4 enables this feature only on ARM64 and disables it automatically on windows and ios (the 4 MB heap arenas of these platforms are smaller than the 8 MB page allocator chunks with 16K pages), and it does not provide kpmemopt. Go 1.24.6 has no such automatic restriction: enable this feature only on ARM64, and do not enable it on windows or ios. In addition, this feature and kpmemopt (optimizing the number of span pages) both adjust the page/span layout and are not recommended to be enabled at the same time: prefer kpmemopt on devices that support GOARM64=v9.0 (such as Kunpeng 950); otherwise use pageshift14.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="pageshift14" GOMAXPROCS=1 go test -bench=BenchmarkMalloc -v -run=^$ runtime/
```

### Span Zero-Clear on First Use

When a span is allocated and used for the first time, the entire span memory is cleared at once, avoiding the repeated overhead of clearing objects one by one.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="clearspan" GOMAXPROCS=1 go test -bench=BenchmarkMalloc -v -run=^$ runtime/
```

### tinysize Adjustment

Increases the allocation unit of the tiny allocator from 16 bytes to 32 bytes, reducing the number of span requests when allocating small objects.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="tinysize" GOMAXPROCS=1 go test -bench=BenchmarkMalloc -v -run=^$ runtime/
```

### Configurable GC Background CPU Utilization

Makes the GC background marking target CPU utilization (gcBackgroundUtilization, fixed at 25% upstream) configurable through an environment variable, where the value equals GOGCRATIO/100. GOGCRATIO ranges from 1 to 99, defaulting to 25. A larger value lets background GC consume more CPU and finish marking faster; a smaller value does the opposite. Note that this is a **runtime** environment variable, not a build-time option.

```bash
# Set at runtime (note: this is a runtime environment variable, not a build-time option).
GOGCRATIO=25 ./your_program
```

### reflect Read-Lock Fast Path

When the function-type cache in reflect.FuncOf hits, a read-lock (RLock) fast path is taken instead of a mutex, reducing lock contention under highly concurrent reflection calls.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="reflectrwlock" GOMAXPROCS=1 go test -bench=. -v -run=^$ reflect
```

### Conditional-Compare Instruction Optimization

On the ARM64 platform, nested conditional branches are converted into conditional-compare instructions (CCMP/CCMN), performing an if-conversion optimization to reduce branch mispredictions. It is recommended to use this together with function alignment (-funcalign).

```bash
# Perform service compilation.
go build -gcflags="all=-ccmp_gen" -ldflags="all=-funcalign=32" .
```

### Enhanced LoopRotate Optimization

Enhances loop rotation by keeping the basic blocks of the inner loop in the middle of the outer loop, reducing jumps between basic blocks (including keeping nested loops in place).

Supported only in Go 1.24.6.

```bash
# Perform service compilation.
go build -gcflags="all=-aggressivelooprotate" .
```

### atomic Optimization

Uses an atomic operation instead of the DMB barrier to update freeIndexForScan, reducing synchronization overhead while preserving the memory visibility required by GC scanning. This feature is ARM64-only.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="atomicvar" GOMAXPROCS=1 go test -bench=BenchmarkMalloc -v -run=^$ runtime/
```

### malloc Prefetch Optimization

Inserts a prefetch operation in the mallocgc fast path to prefetch the memory addresses that will be accessed next, reducing cache misses.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="prefetchmalloc" GOMAXPROCS=1 go test -bench=BenchmarkMalloc -v -run=^$ runtime/
```

### SVE Instruction Support

The assembler adds support for SVE (Scalable Vector Extension) register parsing and instruction encoding, so SVE vector instructions (such as whilele, ld1h, uaddv, ptrue) can be written directly in Plan 9 assembly. This capability is compiled into the toolchain by default and needs no switch; whether the related code path runs at runtime is decided by cpu.ARM64.HasSVE, and platforms without SVE skip it automatically.

```text
This is a toolchain/assembler capability and needs no compile option; it can be used in
.s assembly files that contain SVE instructions. At runtime cpu.ARM64.HasSVE decides
whether the SVE path is taken.
```

### []byte(string([]byte)) Optimization

Recognizes the `[]byte(string([]byte))` pattern and converts it directly into a makeslicecopy call, avoiding unnecessary temporary conversions and memory allocations.

```bash
# Perform service compilation.
go build -gcflags="all=-bytesstringbytesopt" .
```

### Optimizing the Number of Span Pages

The memory page partition expansion optimization solution lies in the generation and optimization of 67 different size classes. These size classes are generated before the service code is compiled, and then are compiled in combination with the content of the runtime library and the memory manager, and finally are linked to the service code to form an executable file. When memory needs to be allocated, the memory manager determines, based on the size class information variable, the page table data volume required by an object. This effectively reduces time consumed in allocating a large quantity of small objects.

![sizeclasses_span.png](images/sizeclasses_span.png)

This design increases the number of objects that can be contained in a single mSpan. As shown in the preceding figure, the memory of 8,192 B can be divided into 314 free object spaces for 24 B objects, and 8 × 8,192 B can be divided into 2,730 free object spaces. In this way, the native space can accommodate multiple times of objects than before. When a large number of small objects are used, the number of times for applying for and operating an mSpan can be effectively reduced.

Option enabling: Append the `kpmemopt` suffix to `GOARM64` to enable this optimization. Building the toolchain automatically turns on `GOEXPERIMENT=pagenum`. The `GOARM64` version must be `v8.2` or later (the option is disabled automatically below `v8.2`). The optimization takes effect only for ARM64 targets: the expanded span layout is selected at compile time, regardless of the CPU model at run time; at run time, only on CPUs with SVE is the size threshold of the malloc header additionally adjusted. Non-ARM64 targets do not enable this optimization and use the default layout.

Supported only in Go 1.24.6.

```bash
# Build the toolchain with kpmemopt (GOEXPERIMENT=pagenum is enabled automatically).
GOARM64="v8.2,kpmemopt" ./make.bash

# Perform service compilation or a singleton test.
GOARM64="v8.2,kpmemopt" GOMAXPROCS=1 go test -bench=BenchmarkMalloc -v -run=^$ runtime/
```

### malloc Optimization Parameter Printing

Prints the runtime parameters of malloc-related optimizations (such as pageSize and the number of pages per span) for diagnosis and for confirming that memory optimizations take effect as expected. This feature is for diagnostic purposes, not a performance optimization, and can be left off in production builds.

Supported only in Go 1.24.6.

```bash
# Diagnosis: print malloc optimization parameters.
GOEXPERIMENT="mallocoptprint" GOMAXPROCS=1 go test -bench=BenchmarkMalloc -v -run=^$ runtime/
```

### Enhanced DSE Optimization

Extends the scenarios covered by Dead Store Elimination (DSE), for example pointer-plus-constant-offset and store-then-load (store-to-load forwarding), eliminating more redundant stores.

Supported only in Go 1.24.6.

```bash
# Perform service compilation.
go build -gcflags="all=-aggressivedse" .
```

### memmove Optimization

The memmove implementation is rewritten for the ARM64 platform. By aligning the copy address, using 128-bit vector instructions (FLDPQ/FSTPQ), and unrolling loops, the throughput of large memory copies is improved.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="memmoveopt" GOMAXPROCS=1 go test -bench=BenchmarkMemmove -v -run=^$ runtime/
```

### PGO Multi-Level Inlining

Extends the inlining strategy of PGO (Profile-Guided Optimization) to support multi-level call chains: it decides whether to inline based on the hotness of actual edges in the inline chain (such as F2→F3) rather than only the top-level call, thereby capturing the inlining benefits of nested calls. PGO must be enabled first (such as -pgo=auto) before using this option.

```bash
# Enable PGO first (such as -pgo=auto), then enable multi-level inlining.
go build -pgo=auto -gcflags="all=-d pgoinline=2" .
```

### memmove Range Prefetch Optimization

On top of the memmove optimization (memmoveopt), the RPRFM range-prefetch instruction is enabled for qualifying large copies to further reduce memory access latency. This feature must be used together with memmoveopt and requires the `GOARM64` version to be `v8.9` or later (it is disabled automatically below v8.9).

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="memmoveopt" GOARM64="v8.9,rprfm" GOMAXPROCS=1 go test -bench=BenchmarkMemmove -v -run=^$ runtime/
```

### ARM64 LDP/STP Instruction Optimization

For consecutive memory addresses being loaded or stored, LDP/STP instructions are used to replace paired LDR/STR instructions, reducing the number of memory access instructions. Optional values: none, off, load, store, all, on.

```bash
# Perform service compilation.
go build -gcflags="all=-d aarch64ldst=all" .
```

### Basic-Block Branch-Prediction Reordering

Based on the branch attributes likely / unlikely / errorlikely, the basic blocks are reordered according to branch-prediction information to reduce jumps.

```bash
# Perform service compilation.
go build -gcflags="all=-d blockpredict=2" .
```

### RCpc Feature Enablement

For load-acquire scenarios, the LDAPR-series RCpc instructions are enabled to optimize LoadAcq operations, reducing memory access latency compared with the DMB barrier.

```bash
# Perform service compilation or a singleton test.
GOARM64="v8.3,rcpc" GOMAXPROCS=1 go test -bench=. -v -run=^$ sync/atomic
```

### Enhanced Prove Optimization

Adds extra bound-check proving rules to further prove data upper bounds and eliminate more bound checks (such as the dead bound checks in mallocgc). In Go 1.24.6, this feature derives the upper bounds from the size class tables of 8K pages, so combined with pageshift14 it may remove bound checks that are needed; do not use the two together. Go 1.26.4 selects the upper bounds according to whether pageshift14 is enabled.

```bash
# Perform service compilation.
go build -gcflags="all=-aggressiveprove" .
```

### bytealg Assembly ABI Switch

The bytealg assembly functions such as Count, IndexByte, and Index are switched from ABI0 (stack-based calling convention) to ABIInternal (register-based calling convention), reducing function call overhead.

Supported only in Go 1.24.6.

```bash
# Perform service compilation or a singleton test.
GOARM64="v8.2,abiinternal" GOMAXPROCS=1 go test -bench=. -v -run=^$ bytes
```

### Function Alignment

Sets the function alignment in bytes (must be a power of two) to optimize instruction-cache (icache) alignment and improve function execution performance. It is often used together with the conditional-compare instruction optimization (ccmp_gen).

```bash
# Perform service compilation.
go build -ldflags="all=-funcalign=32" .
```

### llvm-bolt Binary Layout Optimization Support

llvm-bolt is a post-link binary optimizer. It reorders the function and basic-block layout of a binary according to a profile collected at runtime, improving instruction-cache and branch-prediction hit rates. Optimizing a Go binary requires toolchain support: `-mappingsymbol` makes the linker emit ARM64 mapping symbols that tell code from data, `-d=go119usejumptables=0` disables jump tables (the `all=` prefix is mandatory, otherwise standard library packages are not covered), and external linking preserves the relocations. An llvm-bolt build with Golang support is required (openEuler llvm-bolt 18.1.8-2 or later); `-golang=1` detects the Go version and rebuilds the Go runtime metadata after optimization, and `go tool objdump -d` verifies the result.

```bash
# 1. Perform service compilation.
go build -tags=bolt -buildmode=pie -mappingsymbol -gcflags="all=-d=go119usejumptables=0" \
    -ldflags='-linkmode=external -extld=gcc -extldflags "-fuse-ld=gold -no-pie -Wl,--emit-relocs -Wl,--compress-debug-sections=none"' \
    -o app .

# 2. Sample with perf, collecting branch records on platforms with BRBE.
perf record -e cycles:u -j any,u -F 1003 -o perf.data -p <pid>
# Without BRBE, collect cycles samples only.
perf record -e cycles:u -F 1003 -o perf.data -p <pid>

# 3. Generate the profile; a sample without branch records requires -nl.
perf2bolt -p perf.data -o app.fdata app
perf2bolt -nl -p perf.data -o app.fdata app

# 4. Optimize (add -update-debug-sections to keep debug info; the output grows by about a third).
llvm-bolt app -o app.bolt -data=app.fdata -golang=1 -reorder-blocks=ext-tsp -reorder-functions=hfsort+ -dyno-stats
```

### Disabling LSE Atomics

When the GOARM64 version is v8.1 or later, the compiler implements atomic operations with LSE atomic instructions (such as CASAL and LDADDAL) by default. With the nolse suffix appended to GOARM64, atomic operations are implemented with LDAXR/STLXR exclusive load/store loops instead, for platforms on which LSE atomics perform poorly under high contention. nolse cannot be specified together with the lse suffix.

```bash
# Perform service compilation.
GOARM64="v8.1,nolse" go build .
```

### base64 SIMD Optimization

Adds ARM64 NEON encoding and decoding paths to encoding/base64 to speed up interfaces such as Encode and Decode. The compiler replaces the switch with a compile-time constant, so without the option the SIMD path is not included and the generated code is the same as in the community version. The SIMD path is provided only on ARM64; on other platforms the option has no effect.

```bash
# Perform service compilation or a singleton test.
go test -gcflags="all=-base64simd" -bench=. -v -run=^$ encoding/base64
```

### Small-Size memequal Optimization

Restructures runtime.memequal on ARM64: the small-size path is moved ahead of the 64-byte loop, 16-32 bytes are compared with a 16-byte load-pair head and tail, and 33-63 bytes with a 32-byte NEON head and tail, which speeds up memory comparisons of 16-127 bytes. This feature takes effect only on ARM64.

Supported only in Go 1.26.4.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="memequalopt" GOMAXPROCS=1 go test -bench=Equal -v -run=^$ bytes
```

### Hot Loop Alignment

On ARM64, aligns the loop headers identified as hot by PGO to the 32-byte instruction-fetch window (padding at most 16 bytes), so that the compare and branch instructions of the loop back edge do not straddle a fetch-window boundary. PGO must be enabled as well. Use -d=alignhotlooplog=1/2 to print the alignment log.

Supported only in Go 1.26.4.

```bash
# PGO must be enabled (for example, -pgo=auto).
GOEXPERIMENT="alignhotloop" go build -pgo=auto .
```

### Fetch-Group Alignment

On ARM64, if a dependent instruction pair after a function call straddles a 32-byte fetch-group boundary, each loop iteration costs about one extra cycle. This feature inserts NOP padding in hot loops to avoid the straddle, raising the function alignment to 32 bytes when needed. -d=fetchgroupalign=1 (default) handles only the loops identified as hot by PGO, and =2 handles all loops that contain function calls. Use -d=fetchgroupalignlog=1/2 to print the padding log.

Supported only in Go 1.26.4.

```bash
# Perform service compilation (mode 1 requires PGO).
GOEXPERIMENT="fetchgroupalign" go build -pgo=auto -gcflags="all=-d=fetchgroupalign=1" .
```

### PGO Devirtualization Through Inlining

Local function bodies are serialized before PGO devirtualization, so when a function is inlined, the decoded body is the one before devirtualization and the PGO devirtualization is lost. This feature replays PGO devirtualization after an inlined function body is decoded and recovers the hotness of the corresponding call edges. PGO must be enabled as well. Use -d=pgodevirtlog=1/2 to print the devirtualization log.

Supported only in Go 1.26.4.

```bash
# PGO must be enabled (for example, -pgo=auto).
GOEXPERIMENT="pgodevirtinline" go build -pgo=auto .
```

### Green Tea GC 16-Byte Object Scan Optimization

A 16-byte object contains exactly two pointer words, so its pointer bitmap never crosses a bitmap word. This feature provides a dedicated sparse scan path for 16-byte objects that computes the bitmap base once and directly extracts the two pointer addresses, without the generic bit-enumeration loop.

Supported only in Go 1.26.4.

```bash
# Perform service compilation or a singleton test.
GOEXPERIMENT="greentea16b" GOMAXPROCS=1 go test -bench=ScanObjectsSmall16 -v -run=^$ runtime/
```

### Green Tea GC NEON Span Scan Routing

Adds an ARM64 NEON span scan kernel to the Green Tea GC and, based on the size class of the span and the density of marked objects, chooses the faster of object-by-object scalar scanning and the NEON kernel. With pageshift14, the threshold table for 16K pages is used. This feature takes effect only on ARM64. When used together with greentea16b, the switching threshold for 16-byte objects is adjusted accordingly.

Supported only in Go 1.26.4.

```bash
# Perform service compilation.
GOEXPERIMENT="greentearoute" go build .
```

### Green Tea GC Mark Prefetch

Prefetches the data about to be accessed during Green Tea GC marking: the representative object when a span is queued, the pointer mask and mark bits at the end of the next queued span when a span scan starts, and the mark bits of subsequent target objects in scanObject. This feature takes effect only on ARM64 and applies to both 8K pages and the 16K pages of pageshift14.

Supported only in Go 1.26.4.

```bash
# Perform service compilation.
GOEXPERIMENT="greenteaprefetch" go build .
```
