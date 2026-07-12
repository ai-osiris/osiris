<div align="center">

<img src="assets/OSIRIS.png" alt="OSIRIS logo" width="220">

# OSIRIS

**Open Source IR Integrated System**

An open, low-level **IR** and the integrated system software built on top of it —
letting heterogeneous NPUs serve hyperscale AI models with high performance and
efficiency, and evolve together with the open-source ecosystem.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-early_development-orange.svg)](#project-status)

[한국어 README](README.ko.md) · [Architecture](docs/ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md)

</div>

---

## What is OSIRIS?

OSIRIS is an open-source system-software project for **AI accelerators (NPUs)**.
At its center is a **low-level, openly specified intermediate representation
(IR)**; around that IR, OSIRIS provides the runtime and serving software needed
to run hyperscale LLMs on heterogeneous NPUs.

The premise is simple. AI accelerators ship enormous theoretical throughput, but
turning that peak into *delivered* serving performance requires system software:
a compiler and IR that expose the hardware, a runtime that manages execution and
memory, and a serving path that plugs into the frameworks people already use.
Today that stack is mature for GPUs and thin for NPUs. OSIRIS builds the missing
stack — **openly**, so the community (not a single vendor) can extract
performance from the hardware.

## The idea: an open IR at the center

The GPU world has a deep, mostly-proprietary stack (CUDA, PTX). OSIRIS mirrors
that structure for NPUs, but with an **open** IR as the contract:

```
             GPU stack (today)         OSIRIS (NPU)
 AI model          ●                        ●
 ML framework   PyTorch / TensorFlow    PyTorch / TensorFlow
 Serving        vLLM / SGLang           vLLM / SGLang   ← OSIRIS plugs in
 Unified IR         ●                        ●
 Low-level IR      PTX                   Open IR  (NPU-specific, MLIR-based)
 Kernel/backend  CUDA · Triton          Triton NPU backend
 Runtime          CUDA                  OSIRIS runtime
 Hardware          GPU                   Multi-vendor NPU
```

Because the IR is openly specified, a new NPU backend implements the IR contract
instead of forcing changes throughout the stack — and developers, researchers,
and vendors can all optimize against the same, published target.

## Three pillars

| Pillar | Name | What it is |
|--------|------|------------|
| **Open IR** | *"Everyone's IR"* | A low-level open IR — split into a **compiler IR** (static optimization) and a **runtime IR** (dynamic execution control) — plus visualization and verification tooling. |
| **OSIRIS runtime** | *"Open Runtime"* | The hyperscale-LLM serving system software: plugin backends for open serving frameworks, cluster-scale scheduling, and disaggregated-memory KV-cache management. |
| **Open ecosystem** | *"KoRea → the world"* | A sustainable open-source ecosystem: public repositories, CI/CD, tutorials, community events, and an open reference compiler. |

## Components

| Component | Role |
|-----------|------|
| **Open IR (dual)** | A **compiler IR** for hardware-independent lowering and static optimization, and a **runtime IR** for dynamic execution control, I/O tensor binding, and hardware resource scheduling. MLIR-based. |
| **OSIRIS runtime** | Hyperscale-LLM serving: SLO-aware dynamic scheduling, distributed/parallel execution across heterogeneous NPUs, and automatic model↔NPU selection. Integrates as a plugin backend (starting with vLLM). |
| **KV-cache & memory management** | Active context-memory management over a **tiered / disaggregated** memory pool (NPU HBM → host DRAM → CXL/RDMA remote memory → NVMe), built on the Elastic Memory Platform (EMP), to serve long-context workloads beyond a single device's memory. |
| **OSIRIS-HUD** | A CI/CD test-and-verification system for the stack: performance/monitoring dashboards, framework compatibility checks, and IR-based automatic performance optimization. |
| **Reference HW compiler** | An LLVM/MLIR-based reference compiler over the open IR, usable for education and as an independent path to the IR. |

### Tiered / disaggregated memory (EMP)

Serving large models is increasingly a *memory* problem — weights and KV caches
outgrow on-device memory. OSIRIS manages a multi-tier memory pool so hot data
stays fast and cold data stays cheap:

| Tier | Medium | Rough latency / capacity |
|------|--------|--------------------------|
| T0 | NPU HBM (in-NPU) | ~100 ns · ~80 GB |
| T1 | Host DRAM (in-pod) | ~µs · ~1 TB |
| T2 | Disaggregated pool (CXL / RDMA) | ~µs · ~10 TB |
| T3 | NVMe pool (NVMe-oF) | ~ms · ~100 TB |

This builds on ETRI's open-source **Elastic Memory Platform (EMP)**:
**[github.com/etri/emp](https://github.com/etri/emp)**.

## Why it matters

- **Open, not vendor-locked.** An openly specified IR lets anyone optimize for
  NPUs, instead of depending on a single proprietary SDK.
- **Break the memory wall.** Transparent tiered/disaggregated memory serves
  models and contexts larger than one device's memory.
- **Meet workloads where they are.** OSIRIS plugs in under vLLM / SGLang /
  PyTorch rather than asking users to rewrite their serving stack.
- **Evolve with the ecosystem.** Open frameworks release every few weeks;
  OSIRIS is designed to move with them, not lag behind.

## Project status

> **🚧 Early development.** OSIRIS is at an early stage and is planned as a
> multi-year effort. This repository currently defines the project's scope,
> architecture, and roadmap; component code (the IR specification, runtime,
> OSIRIS-HUD, and reference compiler) will be published here as it stabilizes.
> Interfaces are expected to change.

## Roadmap

**Phase 1 — core technology, single-node & heterogeneous-NPU stack**

- [ ] Open IR requirements and specification (compiler IR, then runtime IR)
- [ ] IR visualization and inference-code verification tooling
- [ ] NPU testbed and KV-cache / memory-management system software
- [ ] OSIRIS runtime v1.0 (single-node serving) and OSIRIS-HUD v1.0 (CI)
- [ ] Reference HW compiler over the open IR

**Phase 2 — distributed / cluster scale-out**

- [ ] Unified, hardened dual IR with broad heterogeneous-NPU support
- [ ] Distributed/parallel scheduling, SLO guarantees, prefill/decode split
- [ ] Large-scale disaggregated-memory KV-cache management
- [ ] OSIRIS v2.0 and OSIRIS-HUD v2.0 (CD + automatic optimization)

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the design in depth.

## Getting started

Component code and build instructions will land here as the stack stabilizes.
In the meantime:

- Read the [architecture overview](docs/ARCHITECTURE.md).
- Explore the memory foundation at [etri/emp](https://github.com/etri/emp).
- See [CONTRIBUTING.md](CONTRIBUTING.md) if you'd like to get involved.

## Contributing

Contributions, issues, and design discussions are welcome. Please read
[CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

Licensed under the [Apache License 2.0](LICENSE).
