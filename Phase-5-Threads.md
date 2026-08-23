# Phase 5 — Thread Parallelism (OpenMP-style)

**File:** `src/thread_data.py`  
**Parallelism:** Data parallel — intra-process (shared memory)  
**Key idea:** Same task (verify), different data (different chunks), same process, shared memory

---

## Architecture

```
python src/thread_data.py --threads 2

One Process (shared memory)
├── Thread 0: ops[0      → 24,999]  → verify  ← Core 0
└── Thread 1: ops[25,000 → 49,999]  → verify  ← Core 1

No message passing — threads share the same registry directly.
No broadcast needed → lower communication overhead than MPI.
```

**Why threads work despite Python's GIL:**  
The GIL prevents parallel execution of *pure Python* code. But `Ed25519PublicKey.verify()` is a **C extension** (OpenSSL via `cryptography` library) that **releases the GIL** during execution. Since 68% of work is in this C extension, genuine parallel CPU execution is achieved without numba or any special setup.

---

## Threads t=2 Result

![Threads t=2](images/phase5_threads_t2.png)

```
threads=2 | chunk/thread: ~25,000 ops
(intra-process, shared memory, GIL released by Ed25519 C extension)

parallel time : 19.970s
T_sequential  : 32.465s
speedup S(2)  : 1.63x
efficiency E(2): 81.3%
```

**MPI p=2 (1.68x) vs Threads t=2 (1.63x):**  
MPI is slightly better because processes are fully isolated — no GIL contention at all. Threads share one GIL, which serialises the 32% serial fraction (JSON, policy, DID resolution). Despite this, threads avoid the registry broadcast cost → efficiency (81.3%) is close to MPI (83.9%).

---

## Threads t=4 Result

![Threads t=4](images/phase5_threads_t4.png)

```
threads=4 | chunk/thread: ~12,500 ops

parallel time : 21.239s
T_sequential  : 32.465s
speedup S(4)  : 1.53x
efficiency E(4): 38.2%
```

**Why t=4 is slower than t=2?**  
At 4 threads on 2 physical cores, all threads compete for the same 2 cores + GIL. The serial 32% fraction becomes a bottleneck — all 4 threads queue for the GIL during JSON/policy work. Context switching overhead on SMT adds further cost. This explains why threads t=4 regresses relative to MPI p=4.

---

## Run commands

```bash
python3 src/thread_data.py --workload data/workload.json --threads 2
python3 src/thread_data.py --workload data/workload.json --threads 4
```
