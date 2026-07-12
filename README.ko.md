<div align="center">

<img src="assets/OSIRIS.png" alt="OSIRIS logo" width="220">

# OSIRIS

**Open Source IR Integrated System**

공개된 저수준 **IR**과, 그 위에 구축한 통합 시스템SW —
이종 NPU가 초거대 AI 모델을 고성능·고효율로 서빙하고,
공개SW 생태계와 함께 진화하도록 합니다.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-early_development-orange.svg)](#프로젝트-상태)

[English README](README.md) · [아키텍처](docs/ARCHITECTURE.md) · [기여 가이드](CONTRIBUTING.md)

</div>

---

## OSIRIS란?

OSIRIS는 **AI 반도체(NPU)** 를 위한 오픈소스 시스템SW 프로젝트입니다. 중심에는
**공개된 저수준 중간표현(IR)** 이 있고, 그 IR을 기반으로 이종 NPU에서 초거대
LLM을 구동하는 런타임·서빙 SW를 제공합니다.

전제는 단순합니다. AI 가속기는 막대한 이론적 연산 성능을 제공하지만, 그 최대치를
실제 서비스 성능으로 전환하려면 시스템SW가 필요합니다 — 하드웨어를 드러내는
컴파일러와 IR, 실행과 메모리를 관리하는 런타임, 그리고 사람들이 이미 쓰는
프레임워크에 붙는 서빙 경로. 이 스택은 GPU에는 성숙해 있지만 NPU에는 얇습니다.
OSIRIS는 그 빠진 스택을 **공개적으로** 구축하여, 특정 벤더가 아닌 커뮤니티가
하드웨어 성능을 끌어낼 수 있게 합니다.

## 핵심 아이디어: 중심에 있는 공개 IR

GPU 세계는 깊지만 대부분 독점적인 스택(CUDA, PTX)을 갖고 있습니다. OSIRIS는
그 구조를 NPU를 위해 재현하되, **공개** IR을 계약(contract)으로 삼습니다.

```
              GPU 스택 (현재)          OSIRIS (NPU)
 AI 모델           ●                        ●
 ML 프레임워크   PyTorch / TensorFlow    PyTorch / TensorFlow
 서빙            vLLM / SGLang           vLLM / SGLang   ← OSIRIS 연동
 통합 IR            ●                        ●
 저수준 IR         PTX                   공개 IR  (NPU 특화, MLIR 기반)
 커널/백엔드     CUDA · Triton          Triton NPU 백엔드
 런타임           CUDA                   OSIRIS 런타임
 하드웨어          GPU                    다중 벤더 NPU
```

IR이 공개 명세이기 때문에, 새로운 NPU 백엔드는 스택 전체를 고치는 대신 IR 계약만
구현하면 됩니다. 개발자·연구자·벤더 모두가 동일하게 공개된 대상을 향해 최적화할 수
있습니다.

## 3대 축

| 축 | 이름 | 내용 |
|----|------|------|
| **공개 IR** | *"모두의 IR"* | 저수준 공개 IR — **컴파일러용 IR**(정적 최적화)과 **런타임용 IR**(동적 실행 제어)로 이원화 — 및 시각화·검증 도구. |
| **OSIRIS 런타임** | *"우리의 OR (Open Runtime)"* | 초거대 LLM 서빙 시스템SW: 공개 서빙 프레임워크용 플러그인 백엔드, 클러스터 수준 스케줄링, 분리형 메모리 KV 캐시 관리. |
| **오픈 생태계** | *"세계의 KR (KoRea)"* | 지속가능한 오픈소스 생태계: 공개 저장소, CI/CD, 튜토리얼, 커뮤니티 행사, 공개 레퍼런스 컴파일러. |

## 구성요소

| 구성요소 | 역할 |
|----------|------|
| **공개 IR (이원화)** | HW 독립적 로우어링·정적 최적화를 위한 **컴파일러용 IR**, 그리고 동적 실행 제어·I/O 텐서 바인딩·HW 자원 스케줄링을 위한 **런타임용 IR**. MLIR 기반. |
| **OSIRIS 런타임** | 초거대 LLM 서빙: SLO 보장 동적 스케줄링, 이종 NPU 분산/병렬 실행, 모델↔NPU 자동 선택. 플러그인 백엔드로 통합(vLLM부터 시작). |
| **KV 캐시·메모리 관리** | **계층형/분리형** 메모리 풀(NPU HBM → 호스트 DRAM → CXL/RDMA 원격 메모리 → NVMe) 위에서 능동 컨텍스트 메모리를 관리하여, 단일 디바이스 메모리를 넘어서는 장문 컨텍스트 워크로드를 서빙. Elastic Memory Platform(EMP) 기반. |
| **OSIRIS-HUD** | 스택을 위한 CI/CD 시험·검증 시스템: 성능/모니터링 대시보드, 프레임워크 호환성 검증, 공개 IR 기반 자동 성능 최적화. |
| **레퍼런스 HW 컴파일러** | 공개 IR을 대상으로 하는 LLVM/MLIR 기반 레퍼런스 컴파일러. 교육용이자 IR에 접근하는 독립 경로. |

### 계층형 / 분리형 메모리 (EMP)

대형 모델 서빙은 점점 *메모리* 문제가 됩니다 — 가중치와 KV 캐시가 디바이스
메모리를 초과합니다. OSIRIS는 다계층 메모리 풀을 관리해 뜨거운 데이터는 빠르게,
차가운 데이터는 저렴하게 둡니다.

| 계층 | 매체 | 대략적 지연 / 용량 |
|------|------|--------------------|
| T0 | NPU HBM (NPU 내부) | ~100 ns · ~80 GB |
| T1 | 호스트 DRAM (파드 내부) | ~µs · ~1 TB |
| T2 | 분리형 풀 (CXL / RDMA) | ~µs · ~10 TB |
| T3 | NVMe 풀 (NVMe-oF) | ~ms · ~100 TB |

이는 ETRI의 오픈소스 **Elastic Memory Platform(EMP)** 을 기반으로 합니다:
**[github.com/etri/emp](https://github.com/etri/emp)**.

## 왜 필요한가

- **공개, 벤더 종속 없음.** 공개 IR 명세로 누구나 NPU를 최적화할 수 있습니다 —
  특정 독점 SDK에 의존하지 않습니다.
- **메모리 장벽 돌파.** 투명한 계층형/분리형 메모리로 단일 디바이스 메모리를
  초과하는 모델과 컨텍스트를 서빙합니다.
- **기존 워크플로 존중.** vLLM / SGLang / PyTorch 아래에 플러그인으로 붙어,
  서빙 스택을 새로 짜지 않아도 됩니다.
- **생태계와 함께 진화.** 공개 프레임워크는 수 주 단위로 릴리즈됩니다. OSIRIS는
  뒤처지지 않고 함께 움직이도록 설계됩니다.

## 프로젝트 상태

> **🚧 초기 개발 단계.** OSIRIS는 초기 단계이며 다년간의 프로젝트로 계획되어
> 있습니다. 현재 이 저장소는 프로젝트의 범위·아키텍처·로드맵을 정의하며,
> 구성요소 코드(IR 명세, 런타임, OSIRIS-HUD, 레퍼런스 컴파일러)는 안정화되는
> 대로 여기에 공개됩니다. 인터페이스는 변경될 수 있습니다.

## 로드맵

**1단계 — 핵심 기술, 단일노드 · 이종 NPU 스택**

- [ ] 공개 IR 요구사항 및 명세 (컴파일러용 IR → 런타임용 IR)
- [ ] IR 시각화 및 추론 코드 검증 도구
- [ ] NPU 테스트베드 및 KV 캐시 / 메모리 관리 시스템SW
- [ ] OSIRIS 런타임 v1.0 (단일노드 서빙), OSIRIS-HUD v1.0 (CI)
- [ ] 공개 IR 기반 레퍼런스 HW 컴파일러

**2단계 — 분산 / 클러스터 확장**

- [ ] 이원화 IR 통합·고도화 및 폭넓은 이종 NPU 지원
- [ ] 분산/병렬 스케줄링, SLO 보장, prefill/decode 분리
- [ ] 대규모 분리형 메모리 KV 캐시 관리
- [ ] OSIRIS v2.0, OSIRIS-HUD v2.0 (CD + 자동 최적화)

자세한 설계는 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)를 참고하세요.

## 시작하기

구성요소 코드와 빌드 방법은 스택이 안정화되는 대로 여기에 공개됩니다.
그 전까지는:

- [아키텍처 개요](docs/ARCHITECTURE.md)를 읽어보세요.
- 메모리 기반 기술은 [etri/emp](https://github.com/etri/emp)에서 살펴보세요.
- 참여를 원하시면 [CONTRIBUTING.md](CONTRIBUTING.md)를 확인하세요.

## 기여

기여, 이슈, 설계 논의를 환영합니다. 먼저 [CONTRIBUTING.md](CONTRIBUTING.md)를
읽어주세요.

## 라이선스

[Apache License 2.0](LICENSE) 하에 배포됩니다.
