# OSIRIS Architecture

**OSIRIS — Open Source IR Integrated System.**

This document describes the design of OSIRIS at a level intended to be stable
even as component code evolves. It is a living document; expect refinement.

> **Status:** early development. This describes the intended design, not a
> finished implementation. Sections marked _(planned)_ are not yet released.

## 1. Design goals

1. **An open IR at the center.** Expose NPU hardware through an openly specified,
   low-level intermediate representation so the community — not a single vendor —
   can optimize against it.
2. **Deliver, don't just peak.** Minimize the gap between an accelerator's
   theoretical throughput and the performance a production service observes.
3. **Non-intrusive integration.** Plug in beneath existing serving frameworks
   (vLLM, SGLang, PyTorch) so users need not rewrite their stacks.
4. **Memory as a first-class resource.** Treat the memory hierarchy — including
   CXL-attached, RDMA-remote, and NVMe tiers — as part of the system.
5. **Evolve with the ecosystem.** Track the fast release cadence of open
   frameworks instead of lagging behind it.

## 2. The stack, and why the IR is open

The GPU software stack is deep and largely proprietary (CUDA, PTX). OSIRIS
mirrors that structure for NPUs, but makes the IR an **open contract**:

```
              GPU stack (today)         OSIRIS (NPU)
 AI model           ●                        ●
 ML framework    PyTorch / TensorFlow    PyTorch / TensorFlow
 Serving         vLLM / SGLang           vLLM / SGLang     (OSIRIS plugs in)
 Unified IR          ●                        ●
 Low-level IR       PTX                   Open IR   (NPU-specific, MLIR-based)
 Kernel/backend   CUDA · Triton          Triton NPU backend
 Runtime           CUDA                   OSIRIS runtime
 Hardware           GPU                    Multi-vendor NPU
```

A new NPU backend implements the IR contract rather than requiring changes
throughout the stack. Integration into serving frameworks is done as a
**plugin** (e.g. a vLLM connector), following patterns like vLLM's hardware
plugin RFC and PyTorch's `PrivateUse1` device extension — so existing serving
code runs on NPUs with minimal change.

## 3. Components

### 3.1 Open IR — dual IR _(planned)_

The IR is split into two cooperating layers:

- **Compiler IR** — for hardware-independent lowering and *static* optimization:
  front-end parsing, a common (HW-independent) IR, and a low-level IR that
  reflects hardware characteristics.
- **Runtime IR** — for *dynamic* execution control: I/O tensor binding and
  hardware-resource scheduling.

The two are connected by IR serialization. The IR is MLIR-based. Openly
specifying it — with documentation and test interfaces — is what makes vendor
neutrality tractable.

Supporting tooling _(planned)_:

- **IR visualization/editing** — explore, inspect, and edit the IR to steer
  optimization.
- **Inference-code verification** — check that IR-driven execution matches a
  reference result (pass/fail).

### 3.2 OSIRIS runtime — the serving system software _(planned)_

The hyperscale-LLM serving layer ("Open Runtime"):

- **Framework integration** — a plugin backend / connector for open serving
  frameworks; the framework keeps request batching and KV-cache logic, while
  OSIRIS maps execution onto NPUs through the runtime IR.
- **Scheduling** — SLO-aware dynamic scheduling, distributed/parallel execution
  across heterogeneous NPUs, automatic model↔NPU selection, and prefill/decode
  separation at cluster scale.
- **KV-cache & memory management** — active context-memory management over a
  tiered/disaggregated memory pool (see §3.3).

### 3.3 KV-cache & tiered / disaggregated memory (EMP)

Large-model serving is bounded by memory as much as by compute: weights and KV
caches routinely exceed on-device memory. OSIRIS manages a multi-tier pool with
locality-aware placement, prefetch, and eviction:

| Tier | Medium | Rough latency | Rough capacity |
|------|--------|---------------|----------------|
| T0 | NPU HBM (in-NPU) | ~100 ns | ~80 GB |
| T1 | Host DRAM (in-pod) | ~µs (DMA over PCIe) | ~1 TB |
| T2 | Disaggregated pool (CXL / RDMA, in-cluster) | ~µs | ~10 TB |
| T3 | NVMe pool (NVMe-oF) | ~ms | ~100 TB |

A KV block API (`get` / `put` / `migrate` / `evict`) sits over the pool, with a
tier orchestrator and per-tier backend adapters. This builds on ETRI's
open-source **Elastic Memory Platform (EMP)** — [etri/emp](https://github.com/etri/emp).

### 3.4 OSIRIS-HUD — CI/CD, verification, and auto-optimization _(planned)_

A test-and-verification system for the stack:

- **CI** — automated build, unit/integration tests, and framework compatibility
  checks against open software (e.g. PyTorch, vLLM).
- **CD & auto-optimization** — an automatic performance-optimization loop that
  uses the open IR to explore optimization strategies (LLM-assisted), with
  result visualization and dashboards.

### 3.5 Reference HW compiler _(planned)_

An LLVM/MLIR-based reference compiler over the open IR (front-end → LLVM-IR →
MLIR optimization → reference hardware). It provides an independent path to the
IR and doubles as teaching material for training NPU/compiler developers.

## 4. Non-goals

- **Being tied to one accelerator vendor.** The open IR exists precisely to
  avoid this.
- **Replacing the serving framework.** OSIRIS integrates under vLLM/SGLang/
  PyTorch; it does not reimplement them.

## 5. Evaluation _(planned)_

Performance claims should be reproducible. The intended evaluation approach
follows **MLPerf Inference** methodology (e.g. tokens/s and tokens/s/watt, P99
latency SLO attainment) over representative open models, run through the
OSIRIS-HUD CI/CD so numbers can be regenerated as the stack changes.

## 6. Glossary

| Term | Meaning |
|------|---------|
| **NPU** | Neural Processing Unit; an AI accelerator. |
| **IR** | Intermediate Representation; the compiler/runtime's internal program form. |
| **MLIR** | Multi-Level IR; a compiler infrastructure the open IR is based on. |
| **CXL** | Compute Express Link; a cache-coherent interconnect for memory expansion and pooling. |
| **RDMA** | Remote Direct Memory Access; low-latency access to remote memory. |
| **KV cache** | Key/Value cache retained during autoregressive LLM inference. |
| **SLO** | Service-Level Objective; e.g. a P99 latency target. |
| **Prefill / Decode** | The two phases of LLM inference; compute-heavy vs. memory-heavy, sometimes run on separate NPU pools. |
| **EMP** | Elastic Memory Platform; the tiered/disaggregated memory foundation. |
