# High-Performance Distributed SSI Gateway — Wiki

**Course:** High Performance Computing — MSc Data Science, University of Messina  
**Student:** Mouazzama Binte Umer (574006)  
**GitHub:** [Repository](https://github.com/Mouazzama-dev/High-Performance-Distributed-SSI-Gateway)

---

## Project Overview

Parallelizing cryptographic Verifiable Credential (VC) verification for an Industry 5.0 smart-factory access-control gateway using MPI (inter-process) and OpenMP-style thread parallelism (intra-process).

### The HPC Problem

Each factory operation requires verification of a **3-level W3C trust chain** (Ed25519 signatures):
- Operator VP proof → verified by operator public key
- Operator VC proof → verified by Dept Admin public key  
- Dept Admin VC proof → verified by Root CA public key

This is **CPU-bound** and **embarrassingly parallel** (operations are independent).  
Blockchain audit logging is **I/O-bound** and **serialised by Ethereum nonce** → isolated as a pipeline stage.

### Stack
| Layer | Technology |
|---|---|
| Inter-process parallelism | `mpi4py` (OpenMPI) |
| Intra-process parallelism | `ThreadPoolExecutor` (OpenMP-style) |
| Cryptography | `cryptography` lib — Ed25519 C extension (releases GIL) |
| DID/VC format | W3C `did:key` + Verifiable Presentation/Credential JSON-LD |
| Blockchain | Ethereum Sepolia via `web3.py` |

---

## Phase-by-Phase Progress

| Phase | What | Result |
|---|---|---|
| [Phase 1](Phase-1-Workload) | Workload generator — W3C VP/VC/DID | 50,000 ops, 8% invalid |
| [Phase 2](Phase-2-Verify-Core) | verify_core.py — CPU-bound hot path | 0.64ms/op, 68% Ed25519 |
| [Phase 3](Phase-3-Sequential) | Sequential baseline | **T_seq = 32.2s** |
| [Phase 4](Phase-4-MPI) | Pure MPI data parallelism | S(2)=1.68x, S(4)=2.08x |
| [Phase 5](Phase-5-Threads) | Pure threads (OpenMP-style) | S(2)=1.63x, S(4)=1.53x |
| [Phase 6](Phase-6-Hybrid) | Hybrid MPI × threads | S(4)=1.95x |
| [Phase 7](Phase-7-Pipeline) | Task parallelism — pipeline | S(2)=1.03x skip-chain |
| [Phase 8](Phase-8-Blockchain) | MPI with-chain (2 wallets) | **S(2)=2.12x** ⭐ |
| [Phase 9](Phase-9-Results) | Benchmarks + plots | All results |

---

## Final Results Summary

| Config | PE | Time | Speedup | Efficiency |
|---|---|---|---|---|
| Sequential | 1 | 32.2s | 1.00x | — |
| MPI p=2 | 2 | 19.3s | 1.68x | 83.9% |
| MPI p=4 (SMT) | 4 | 15.6s | 2.08x | 52.0% |
| Threads t=2 | 2 | 20.0s | 1.63x | 81.3% |
| Hybrid 2×2 | 4 | 16.6s | 1.95x | 48.8% |
| Pipeline skip-chain | 2 | 31.4s | 1.03x | 51.6% |
| **MPI with-chain p=2** | **2** | **60.1s** | **2.12x** | **106%** ⭐ |

Hardware: Intel i5-7200U — 2 physical cores, SMT ON (4 logical)
