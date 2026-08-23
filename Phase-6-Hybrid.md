# Phase 6 — Hybrid MPI × Threads

**File:** `src/hybrid.py`  
**Parallelism:** Data parallel — inter-process MPI + intra-process threads  
**Key idea:** MPI between ranks (separate processes), threads within each rank (shared memory)

---

## Architecture

```
mpiexec -n 2 python src/hybrid.py --threads 2

Rank 0 (Process, Core 0):          Rank 1 (Process, Core 1):
  ├── Thread 0: sub-chunk 0           ├── Thread 0: sub-chunk 2
  └── Thread 1: sub-chunk 1           └── Thread 1: sub-chunk 3
  [shared memory within rank]         [shared memory within rank]
         ↕  MPI message passing ↕
         (bcast, scatter, gather)

Total PE = ranks × threads = 2 × 2 = 4
```

**Two axes of parallelism combined:**
- **Inter-process (MPI):** Ranks have separate memory, communicate via messages — no GIL shared between ranks
- **Intra-process (threads):** Threads within a rank share memory — no message passing needed within a rank

---

## Hybrid 2×1 (pure MPI comparison)

![Hybrid 2x1](images/phase6_hybrid_2x1.png)

```
MPI ranks=2 | threads/rank=1 | total PE=2 (2×1)

parallel time : 20.540s
speedup S(2)  : 1.58x    ← similar to pure MPI p=2 (1.68x)
efficiency E(2): 79.0%
```

---

## Hybrid 1×2 (pure threads comparison)

![Hybrid 1x2](images/phase6_hybrid_1x2.png)

```
MPI ranks=1 | threads/rank=2 | total PE=2 (1×2)

parallel time : 26.844s
speedup S(2)  : 1.21x    ← worse than pure threads t=2 (1.63x)
efficiency E(2): 60.5%
```

**Why 1×2 is slower than pure threads t=2?**  
1 MPI rank = full MPI overhead (bcast, gather) but only 1 rank computing. The broadcast cost is paid but the parallelism benefit is only from threads — combined overhead exceeds the gain.

---

## Hybrid 2×2 (true hybrid — best at p=4)

![Hybrid 2x2](images/phase6_hybrid_2x2.png)

```
MPI ranks=2 | threads/rank=2 | total PE=4 (2×2)

rank 0 (2 threads): 16.625s
rank 1 (2 threads): 16.154s    ← nearly equal → good load balance

parallel time : 16.625s
T_sequential  : 32.465s
speedup S(4)  : 1.95x    ← BEST at p=4
efficiency E(4): 48.8%
```

**Hybrid 2×2 vs pure MPI p=4 (2.08x):**  
MPI p=4 is slightly faster on this 2-core machine because all 4 processes have full CPU isolation (no GIL). On a 6-core machine, hybrid 2×2 (or 3×2) would outperform pure MPI because each rank gets dedicated physical cores for its threads to run on without SMT contention.

---

## Run commands

```bash
# 2 ranks × 1 thread (compare with pure MPI p=2)
mpiexec -n 2 python3 src/hybrid.py --workload data/workload.json --threads 1

# 1 rank × 2 threads (compare with pure threads t=2)
mpiexec -n 1 python3 src/hybrid.py --workload data/workload.json --threads 2

# 2 ranks × 2 threads = 4 PE (true hybrid)
mpiexec -n 2 python3 src/hybrid.py --workload data/workload.json --threads 2
```
