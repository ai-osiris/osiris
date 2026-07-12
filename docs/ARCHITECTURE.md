# OSIRIS Architecture

This document describes the design of OSIRIS at a level intended to be stable
even as component code evolves. It is a living document; expect refinement.

> **Status:** early development. This describes the intended design, not a
> finished implementation. Sections marked _(planned)_ are not yet released.

## 1. Design goals

1. **Deliver, don't just peak.** Minimize the gap between an accelerator's
   theoretical throughput and the performance a production service observes.
2. **Vendor neutrality.** Support heterogeneous accelerators through an openly
   specified interface rather than a single proprietary SDK.
3. **Non-intrusive integration.** Plug in beneath existing serving frameworks
   (vLLM, SGLang, PyTorch) so users need not rewrite their stacks.
4. **Memory as a first-class resource.** Treat the memory hierarchy — including
   CXL-attached, RDMA-remote, and NVMe tiers — as part of the system, not an
   afterthought.

## 2. Layered view

```
Application / API endpoint
        │
Serving frameworks   ── vLLM · SGLang · PyTorch
        │  (OSIRIS plugin backend)
        ▼
OSIRIS
  ├─ Open IR              low-level intermediate representation
  ├─ Compiler & optimizer lowering + accelerator-aware passes
  ├─ Runtime              scheduling, allocation, data movement
  └─ EMP                  tiered / disaggregated memory
        │
NPU hardware (heterogeneous vendors)
```

OSIRIS is deliberately positioned at the **system-software** layer. It does not
provide request routing, SLO-based placement, or multi-node service
orchestration — those belong to the frameworks above it. OSIRIS owns everything
between "a framework hands us a model/graph" and "the accelerator executes it".

## 3. Components

### 3.1 Open IR _(planned)_

A low-level, openly specified intermediate representation for accelerator
kernels. The Open IR is the **contract** between the compiler front-end and the
runtime/backends:

- Front-ends lower framework graphs (e.g. from PyTorch) into the Open IR.
- Backends consume the Open IR to generate accelerator-specific execution.

An open specification is what makes vendor neutrality tractable: a new NPU
backend implements the IR contract rather than requiring changes throughout the
stack.

### 3.2 Compiler & optimizer _(planned)_

Lowers models to the Open IR and applies accelerator-aware optimization passes,
for example:

- operator fusion,
- memory layout selection,
- scheduling of compute and data movement.

### 3.3 Runtime _(planned)_

Owns on-device execution:

- **Scheduling** of kernels and dependencies.
- **Memory management** on and around the device.
- **Data movement** between host, device, and the extended memory tiers exposed
  by EMP.

### 3.4 EMP — Elastic Memory Platform

Large-model serving is bounded by memory as much as by compute: model weights
and KV caches routinely exceed on-device memory. EMP unifies heterogeneous
memory into a single, transparent address space:

- host DRAM,
- CXL-attached expansion memory,
- RDMA-attached remote memory,
- NVMe storage.

Page-level placement and migration keep hot data in fast tiers and cold data in
slow ones, minimizing the effective cost of the hierarchy. Crucially, EMP is
designed to apply **transparently** — existing applications and framework code
run unmodified.

EMP builds on ETRI's open-source memory platform: **[etri/emp](https://github.com/etri/emp)**.

### 3.5 NPU plugin backend _(planned)_

The integration surface with serving frameworks. The initial target is a
**vLLM backend**: vLLM continues to own request batching and KV-cache logic,
while the OSIRIS backend maps execution onto the accelerator via the Open IR and
runtime. Additional framework backends can follow the same pattern.

## 4. Non-goals

- **Request routing / load balancing across services.** Handled above OSIRIS.
- **Model-level orchestration (PD disaggregation, prefix-cache-aware routing,
  SLO placement).** These are framework concerns.
- **Being tied to one accelerator vendor.** The Open IR exists precisely to
  avoid this.

## 5. Evaluation _(planned)_

Performance claims should be reproducible. The intended evaluation harness is
based on **MLPerf Inference** methodology, using representative open models, so
that reported numbers can be independently reproduced.

## 6. Glossary

| Term | Meaning |
|------|---------|
| **NPU** | Neural Processing Unit; an AI accelerator. |
| **IR** | Intermediate Representation; the compiler's internal program form. |
| **CXL** | Compute Express Link; a cache-coherent interconnect for memory expansion and pooling. |
| **RDMA** | Remote Direct Memory Access; low-latency access to remote memory. |
| **KV cache** | Key/Value cache retained during autoregressive LLM inference. |
| **EMP** | Elastic Memory Platform; OSIRIS's tiered/disaggregated memory layer. |
