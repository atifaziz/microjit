---
title: Performance & Benchmarks
description: Real measured execution speed, cold compile times, and NativeAOT metrics across Regine, NCalc, Fluid, and Jint on Linux x64 (.NET 10).
---

All benchmarks below are reproducible directly from the standalone NuGet-backed sample projects in `samples/` on **Ubuntu 24.04 x64 (AVX2, .NET 10)** with `AllowUnsafeBlocks=false`. Every workload verifies exact result parity before timing.

## 1. Regex Execution — `Regine 0.1.1`

`samples/MicroJit.Sample.Regine` lowers Regine's bytecode + SIMD prefilters to MicroJit IR using 256-bit AVX2 `VPSHUFB` scan stubs and fused hoisted `BufWindow` slices on a 51,950-character log/prose corpus:

| Workload | Matches | Regine Tier-0 Interp (AOT) | MicroJit x64 (AOT) | Regine `IlCompiler` (JIT) | .NET `Compiled` | Speedup vs AOT Tier-0 |
|---|---:|---:|---:|---:|---:|---:|
| `IsoDate` (`\d{4}-\d{2}-\d{2}`) | 301 | 214.2 µs | **38.3 µs** | 18.8 µs | 35.3 µs | **5.60×** |
| `Email` | 121 | 142.8 µs | **37.8 µs** | 26.5 µs | 1067.1 µs | **3.78×** |
| `Url` | 120 | 88.3 µs | **46.6 µs** | 30.1 µs | 38.7 µs | **1.89×** |
| `WordRun` (`\b\w+\b`) | 9,441 | 868.9 µs | **661.0 µs** | 213.8 µs | 789.1 µs | **1.31×** |
| `JsonString` | 120 | 37.5 µs | **11.9 µs** | 8.8 µs | 31.5 µs | **3.15×** |
| `LookbehindPrice` (`(?<=\$)\d+`) | 61 | 19.0 µs | **7.4 µs** | 8.7 µs | 135.3 µs | **2.57×** |

- MicroJit runs **1.31×–5.60× faster** than Regine's AOT Tier-0 interpreter and **beats Regine's `DynamicMethod` `IlCompiler`** on `LookbehindPrice` (**7.4 µs vs 8.7 µs**) while remaining 100% NativeAOT-compatible.

## 2. Expression Evaluation — `NCalcSync 7.7.0`

`samples/MicroJit.Sample.NCalc` compares MicroJit (`ExecutionSession.InvokeF64` via the trap-free Direct-F64 ABI + direct `libm` transcendentals + `[SuppressGCTransition]`) against NCalc's interpreter and `NCalc.LambdaCompilation` (`FastExpressionCompiler` + RyuJIT):

| Expression | NCalc Interp (AOT) | MicroJit Session (AOT) | NCalc `ToLambda` (JIT) | Speedup vs AOT Interp | Cold Compile + 1st Run (MJ vs FEC) |
|---|---:|---:|---:|---:|---:|
| `Polynomial` | 2632.5 ns | **7.3 ns** | 3.5 ns | **358.8×** | **41.7 µs** vs 366.6 µs (**8.8× faster**) |
| `MathFormula` | 1513.4 ns | **7.4 ns** | 5.2 ns | **203.9×** | **30.0 µs** vs 395.4 µs (**13.2× faster**) |
| `PricingRule` | 1866.2 ns | **7.5 ns** | 4.5 ns | **249.4×** | **48.1 µs** vs 475.2 µs (**9.9× faster**) |
| `Transcendental` | 1362.4 ns | **33.2 ns** | 29.9 ns | **41.1×** | **26.2 µs** vs 300.8 µs (**11.5× faster**) |

- **41.1×–358.8× faster** execution than NCalc's interpreter (and within **2.2–3.8 ns** of RyuJIT `ToLambda`, while remaining 100% NativeAOT-compatible).
- **8.8×–13.2× faster** cold compile + first evaluation than `FastExpressionCompiler` (`ToLambda`), because MicroJit emits direct-register machine code in a single pass without IL verification or RyuJIT tiering.

## 3. Liquid Templates — `Fluid.Core 3.0.1`

`samples/MicroJit.Sample.Fluid` lowers Fluid Liquid templates both via `FluidMicroJitCompiler` (packed 64-bit `WindowStoreI64` + pure-native `write_i32`) and via `FluidDirectObjectCompiler` (zero-callback cooperative `IrType.ObjPtr` direct class/string/`T[]` access + Phase 3 polymorphic `ICatalogLine[]` GDV with Tier-1 inline caches):

| Template | Mode | Output Chars | Fluid Render | MicroJit (`Span<char>`) | Speedup |
|---|---|---:|---:|---:|---:|
| `OrderCard` | Scalar + helper callback | 89 | 12.87 µs | **0.54 µs** | **23.8×** |
| `HtmlTable50` | Scalar + native `write_i32` | 1,651 | 46.29 µs | **4.95 µs** | **9.3×** |
| `StatusBanner` | Scalar + helper callback | 36 | 1.77 µs | **0.62 µs** | **2.8×** |
| `OrderCard(Obj)` | Direct `ObjPtr` + `ObjSliceWindow` | 89 | 4.22 µs | **0.08 µs** | **55.2×** |
| `StatusBanner(Obj)` | Direct `ObjPtr` + `ObjSliceWindow` | 36 | 3.44 µs | **0.13 µs** | **25.6×** |
| `Invoice12(Obj[])` | Nested class + `T[12]` loop | 471 | 23.72 µs | **1.01 µs** | **23.4×** |
| `Catalog12(MonoIC)` | Polymorphic `ICatalogLine[12]` (`O2` Mono IC) | 456 | 15.38 µs | **1.08 µs** | **14.2×** |
| `Catalog12(Poly4)` | Polymorphic `ICatalogLine[12]` (`O2` 4-way Mega) | 450 | 28.45 µs | **0.95 µs** | **30.0×** |

## 4. JavaScript Numeric JIT Tier — `Jint 4.18.2`

`samples/MicroJit.Sample.Jint` parses JavaScript functions with Jint's Acornima parser and compiles numeric loops, branches, `Math.*`, and recursive calls into MicroJit IR with `CheckFuel` sandboxing:

| Function | Result | Jint Engine | MicroJit x64 | Speedup |
|---|---:|---:|---:|---:|
| `mandelbrot` | 127 | 181.94 µs | **6.41 µs** | **28.4×** |
| `countPrimes` | 95 | 694.20 µs | **71.90 µs** | **9.7×** |
| `pricingBatch` | 27603.32 | 197.81 µs | **13.18 µs** | **15.0×** |
| `fib(20)` | 6765 | 10512.05 µs | **325.07 µs** | **32.3×** |

## 5. Zero-Reflection .NET Interop (`DotNetInteropBenchmarks`, Phases 1–4)

Measured with `BenchmarkDotNet` (`--pr --filter "*DotNetInterop*"`, Linux x64 `.NET 10`, `O2`, **0 B allocated** on every execution path) comparing direct C# (RyuJIT), pre-interop `JitExpression.Invoke` delegate callbacks, and MicroJit's zero-reflection struct, class/string/array, GDV/IC, and GC write-barrier pipelines:

| Phase & Scenario | C# Direct (RyuJIT) | Delegate Callbacks | MicroJit (`O2`) | Speedup vs. Callbacks | Ratio vs. RyuJIT | `O2` Code Size (x64) |
|---|---:|---:|---:|---:|---:|---:|
| **Phase 1** — Single unmanaged struct (`UsingStruct<T>`) | 2.51 ns | 1,309.0 ns | **4.86 ns** | **269×** | 1.94× | 256 B |
| **Phase 1** — 1,024-struct span scan (`ForEachStruct` + promotion) | 1,066.6 ns | 137,680.5 ns | **1,359.9 ns** | **101×** | 1.27× | 304 B |
| **Phase 1** — 1,024-struct two-buffer transform (`StoreStruct`) | 3,291.7 ns | — | **3,560.5 ns** | — | 1.08× | 560 B |
| **Phase 1** — Scalar `Vec2` promotion → Direct-F64 / AVX2 `InvokeBatch` (4,096) | 2.52 ns / 7.72 µs | — | **2.60 ns / 6.80 µs** | — | **1.03× / 0.88×** | 88 B |
| **Phase 2** — Single managed class (`JitField.Class` Handle) | 3.82 ns | 2,643.7 ns | **14.09 ns** | **188×** | 3.69× | — |
| **Phase 2** — 1,024-object array scan (`ForEachArray` + GVN `CheckNotNull`) | 2,905.7 ns | 350,959.2 ns | **4,035.7 ns** | **87×** | 1.39× | 312 B |
| **Phase 2** — 1,024-object in-place mutation (`ForEachArray`) | 1,795.6 ns | — | **2,292.5 ns** | — | 1.28× | — |
| **Phase 3** — 1,024 polymorphic `IPricedLine[]` (Tier-1 Mono IC, 6 variants) | 3,820.4 ns | 142,026.3 ns | **5,066.6 ns** | **28.0×** | 1.33× | 616 B |
| **Phase 3** — 1,024 polymorphic `IPricedLine[]` (6-way Megamorphic) | 4,434.8 ns | 142,026.3 ns | **5,666.1 ns** | **25.1×** | 1.28× | 616 B |
| **Phase 4** — 1,024 ref-field writes (`ObjStoreObj` GC write barrier) | 1.41 µs | 49.13 µs | **5.46 µs** | **9.0×** | 3.87× | 195 B |
| **Phase 4** — 1,024 ref-field `null` clears (zero-barrier fast path) | 1.32 µs | — | **1.32 µs** | — | **1.00×** | 127 B |
| **Phase 4** — 1,024 ref-array swaps (`WindowStoreObj` + covariance) | 1.40 µs | 58.81 µs | **7.09 µs** | **8.3×** | 5.07× | 338 B |
| **Phase 4** — 1,024 embedded struct-in-class (`ClassStruct` / `StoreStruct`) | 1.33 µs / 1.99 µs | 59.51 µs | **1.48 µs / 1.95 µs** | **40.3×** | **1.11× / 0.98×** | 169 B / 197 B |

## 6. End-to-End NativeAOT Binary Metrics

Publishing `samples/MicroJit.NativeAotSmoke` with `dotnet publish -c Release -r linux-x64` (`PublishAot=true`, `AllowUnsafeBlocks=false`, `TreatWarningsAsErrors=true`) — and verified in CI on both `linux-x64` and `linux-arm64` NativeAOT:

- **`RuntimeFeature.IsDynamicCodeCompiled`**: `False`
- **`RuntimeFeature.IsDynamicCodeSupported`**: `False`
- **All 16 end-to-end checks passing inside NativeAOT** (zero AOT/trim warnings):
  - Dynamic `F64`/`F32`/FMA/Direct-ABI formulas, direct `libm` transcendentals, lazy auto-vectorized `InvokeBatch`, 8-arg calls, 100k tail calls, and all 6 optimization presets (`O0`–`Oz`) + background tiered compilation.
  - Dynamic AVX2 + `BufWindow` ISO-date regexes, `CopyDataToBuf`, scoped `CodeArena`, `RetainIr = false`, `JitMemoryStats` / `Meter`, `[UnmanagedCallersOnly]` host callbacks + exception propagation, generational `HandleTable` ABA protection, and concurrent `Invoke` + `Dispose`.
  - **Phases 1–4 zero-reflection interop in NativeAOT**: `LayoutKind.Auto` unmanaged struct accessors & `ForEachStruct` (0 B alloc) + promoted Direct-F64/SIMD `Vec2`; cooperative `ObjPtr` class/nested-`ObjectRef`/string/`T[]` access via `[UnsafeAccessor]` (`NullReference` trap, 0 B alloc); `MethodTable*` GDV & Tier-0 → Tier-1 Mono/Bi/Mega inline caches (`deopts=2`, 0 B alloc); and native GC write barriers (`Gen2 ← Gen0` compacting GC stress), CoreCLR/NativeAOT union-`MethodTable` array covariance checks (`TypeMismatch` trap), and zero-copy embedded struct-in-class access.

## 7. Authoritative BenchmarkDotNet Suite & PR Regression Gate

`benchmarks/MicroJit.Benchmarks` provides an authoritative **BenchmarkDotNet** suite covering pure syscall-free code generation (x64, ARM64, WebAssembly 2.0, IR optimization, and expression-tree lowering), end-to-end native compilation, managed allocations, emitted code size, steady-state native execution, SIMD scanning/batching, IR interpreter optimization, CLR interop (all 29 `DotNetInteropBenchmarks` PR cases & 156 `codesize.json` entries), and tiered compilation startup across all six optimization presets (`O0`–`Oz`) — including an 845-op, ~46-block `LargeCfg` stress workload to catch superlinear compiler regressions. Every runtime benchmark verifies exact parity against unoptimized `IrInterpreter` during `[GlobalSetup]`.

```bash
# Curated PR regression gate (all slices, or split by --slice codegen / --slice runtime)
dotnet run -c Release --project benchmarks/MicroJit.Benchmarks/MicroJit.Benchmarks.csproj -- --pr
dotnet run -c Release --project benchmarks/MicroJit.Benchmarks/MicroJit.Benchmarks.csproj -- --pr --slice codegen
dotnet run -c Release --project benchmarks/MicroJit.Benchmarks/MicroJit.Benchmarks.csproj -- --pr --slice runtime

# Full authoritative suite across all 6 presets (O0, O1, O2, O3, Os, Oz)
dotnet run -c Release --project benchmarks/MicroJit.Benchmarks/MicroJit.Benchmarks.csproj -- --full

# Filter to a specific workload or category (codegen, pure-codegen, compile, x64, arm64, wasm, ir, runtime, simd, tiering, interpreter, interop)
dotnet run -c Release --project benchmarks/MicroJit.Benchmarks/MicroJit.Benchmarks.csproj -- --filter "*LargeCfg*"
dotnet run -c Release --project benchmarks/MicroJit.Benchmarks/MicroJit.Benchmarks.csproj -- --anyCategories pure-codegen

# Fast Dry-job parity & smoke verification
dotnet run -c Release --project benchmarks/MicroJit.Benchmarks/MicroJit.Benchmarks.csproj -- --smoke

# Compare two BenchmarkDotNet artifact directories locally (base vs. head)
dotnet run .github/scripts/compare-benchmarks.cs -- --base ./artifacts/base --head ./artifacts/head --markdown-out ./artifacts/report.md --fail-on-pr-gate
```

On pull requests touching `src/MicroJit/` or `benchmarks/`, `.github/workflows/benchmarks.yml` runs the `codegen` and `runtime` slices **in parallel** — within each slice, the **base** and **PR head** commits execute back-to-back on the same runner to eliminate cross-VM hardware drift — then merges both slices into a single sticky PR report and gates on:
- **Managed allocation regressions** *(PR blocking, deterministic)*: Any `0 B → > 0 B` regression on zero-alloc hot paths, or ≥ +5% (and ≥ +32 B).
- **Emitted code size regressions** *(PR blocking, deterministic)*: ≥ +5% (and ≥ +16 B) across x86-64, ARM64, or WebAssembly 2.0 in `codesize.json`.
- **Pure-codegen timing regressions** *(PR blocking)*: Median slowdown ≥ +35% (`p ≤ 0.01`, Δ ≥ 500 ns) on syscall-free codegen suites (`EmitX64*`, `EmitArm64*`, `EmitWasm*`, `OptimizeIr*`, `LowerExpr*`), isolating algorithmic compiler regressions without `mmap`/`munmap` jitter.
- **General timing regressions & warnings** *(advisory on PRs; blocking on manual `--fail-on-regression` runs)*: Median slowdown ≥ +15% with two-sided Mann-Whitney U `p ≤ 0.01` and Δ ≥ 1.5 ns (with warnings for ≥ +7%, `p ≤ 0.05`).

## Running the Ecosystem Sample Benchmarks

```bash
dotnet run -c Release --project samples/MicroJit.Sample.Regine/MicroJit.Sample.Regine.csproj
dotnet run -c Release --project samples/MicroJit.Sample.NCalc/MicroJit.Sample.NCalc.csproj
dotnet run -c Release --project samples/MicroJit.Sample.Fluid/MicroJit.Sample.Fluid.csproj
dotnet run -c Release --project samples/MicroJit.Sample.Jint/MicroJit.Sample.Jint.csproj
```
