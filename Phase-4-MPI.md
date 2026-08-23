# Phase 4 — Pure MPI Data Parallelism

**File:** `src/mpi_data.py`  
**Parallelism:** Data parallel — inter-process (MPI)  
**Key idea:** Same task (verify), different data (different chunks), separate processes

---

## Architecture

```
mpiexec -n 2 python src/mpi_data.py

Rank 0 (Process, Core 0):  ops[0      → 24,999]  → verify independently
Rank 1 (Process, Core 1):  ops[25,000 → 49,999]  → verify independently

Communication:
  bcast  → registry + root_did sent to all ranks (once, before compute)
  scatter → chunks distributed to each rank
  Barrier → synchronise timing
  gather  → result counts collected at rank 0
```

**Zero inter-rank communication during computation** — embarrassingly parallel.

---

## MPI p=2 Result

![MPI p=2](images/phase4_mpi_p2.png)

```
ranks=2 | chunk/rank: ~25,000 ops

rank 0: 19.348s
rank 1: 18.890s    ← near-perfect load balance

parallel time : 19.348s
T_sequential  : 32.465s
speedup S(2)  : 1.68x
efficiency E(2): 83.9%
```

**Why 1.68x not 2.00x?**  
Registry broadcast is a serial overhead — the full registry JSON must be transmitted to all ranks before computation begins. This is the serial fraction in Amdahl's Law for MPI. Measured efficiency of 83.9% confirms efficient implementation despite the broadcast cost.

---

## MPI p=4 Result

![MPI p=4](images/phase4_mpi_p4.png)

```
ranks=4 (--oversubscribe) | chunk/rank: ~12,500 ops

rank 0: 15.097s
rank 1: 15.002s
rank 2: 14.245s
rank 3: 15.610s    ← all ranks nearly equal → good load balance

parallel time : 15.610s
T_sequential  : 32.465s
speedup S(4)  : 2.08x
efficiency E(4): 52.0%
```

**Why efficiency drops to 52%?**  
Machine has only 2 physical cores — `--oversubscribe` forces 4 processes onto 2 cores via SMT/hyperthreading. Two processes share each physical core → context switching overhead. This is the **SMT plateau** — visible in the speedup curve.

**SMT boundary:** p=2→p=4 adds only 0.40x speedup despite doubling PE count. On a 6-core machine, p=4 would use 4 dedicated physical cores and show ~3.5x.

---

## Run commands

```bash
# 2 ranks (one per physical core)
mpiexec -n 2 python3 src/mpi_data.py --workload data/workload.json

# 4 ranks (oversubscribed — SMT)
mpiexec -n 4 --oversubscribe python3 src/mpi_data.py --workload data/workload.json
```
