<div align="center">

<img src="assets/OSIRIS.png" alt="OSIRIS logo" width="220">

# OSIRIS

**Open System-software Infrastructure for Reconfigurable Inference Stacks**

A vendor-neutral system-software stack that turns the raw potential of AI
accelerators (NPUs) into real, delivered serving performance.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-early_development-orange.svg)](#project-status)

[한국어 README](README.ko.md) · [Architecture](docs/ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md)

</div>

---

## What is OSIRIS?

OSIRIS is a **low-level system-software stack for NPU-based AI inference**.
It sits *below* the serving frameworks you already know — vLLM, SGLang,
PyTorch — and answers a single question:

> **How do you run code on an NPU *efficiently*?**

Modern AI accelerators ship with enormous theoretical throughput, but the gap
between that peak number and the performance a real service actually sees is
large. That gap lives in the system software: the intermediate representation,
the compiler, the runtime, the memory hierarchy, and the backend that talks to
the silicon. OSIRIS is the stack that closes it.

Unlike accelerator-specific toolchains, OSIRIS is designed to be
**vendor-neutral**: it targets heterogeneous accelerators (multiple NPU
vendors, GPUs) through a common, openly specified interface rather than a
single proprietary SDK.

## Where OSIRIS fits

```
┌───────────────────────────────────────────────┐
│  Application / API endpoint                     │
├───────────────────────────────────────────────┤
│  Serving frameworks   vLLM · SGLang · PyTorch   │  ← OSIRIS plugs in here
├───────────────────────────────────────────────┤
│  ▼  OSIRIS                                      │
│     • Open IR            (low-level)            │
│     • Compiler & optimizer                      │
│     • Runtime            (scheduling, memory)   │
│     • Tiered / disaggregated memory (EMP)       │
│     • NPU plugin backend                        │
├───────────────────────────────────────────────┤
│  NPU hardware   (heterogeneous vendors)         │
└───────────────────────────────────────────────┘
```

OSIRIS is the **system software that talks directly to the accelerator** —
not a higher-level orchestration or routing framework.

## Core components

| Component | Role |
|-----------|------|
| **Open IR** | An openly specified, low-level intermediate representation for accelerator kernels — the contract between compiler and runtime. |
| **Compiler & optimizer** | Lowers models to the Open IR and applies accelerator-aware optimizations (operator fusion, scheduling, layout). |
| **Runtime** | Manages on-device execution: scheduling, memory allocation, and data movement. |
| **EMP — Elastic Memory Platform** | Unifies heterogeneous memory (host DRAM, CXL-attached memory, RDMA remote memory, NVMe) into a single transparent address space, so large models are not bottlenecked by device memory capacity. |
| **NPU plugin backend** | Bridges serving frameworks (starting with vLLM) to OSIRIS so existing workloads run on NPUs with minimal changes. |

### Elastic Memory Platform (EMP)

Serving large models is increasingly a *memory* problem, not a compute problem —
KV caches and model weights outgrow on-device memory. EMP addresses this by
presenting host DRAM, CXL-expanded memory, RDMA-attached remote memory, and
NVMe storage as one address space, with page-level placement and migration to
minimize the performance cost of the memory hierarchy. It applies
transparently, without requiring changes to the application.

> EMP builds on ETRI's open-source memory platform work:
> **[github.com/etri/emp](https://github.com/etri/emp)**

## Why it matters

- **Close the peak-to-delivered gap.** Convert an accelerator's theoretical
  throughput into performance real services can use.
- **Break the memory wall.** Serve models larger than a single device's memory
  through transparent tiered/disaggregated memory.
- **Stay vendor-neutral.** An open IR and plugin backends avoid lock-in to any
  single accelerator SDK.
- **Meet workloads where they are.** Integrate under vLLM/SGLang/PyTorch
  instead of asking users to rewrite their serving stack.

## Project status

> **🚧 Early development.** OSIRIS is at an early stage. This repository
> currently defines the project's scope, architecture, and roadmap; component
> code will be published here as it stabilizes. Interfaces are expected to
> change. Follow the repository for updates.

## Roadmap

- [ ] Publish the Open IR specification (draft)
- [ ] vLLM plugin backend — reference integration
- [ ] Runtime: scheduling and on-device memory management
- [ ] EMP integration for tiered / disaggregated memory
- [ ] Compiler optimization passes
- [ ] Benchmarks and reproducible evaluation harness (MLPerf-Inference-based)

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
