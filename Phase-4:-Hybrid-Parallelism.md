Part 3 — Hybrid Parallelism (MPI + Data Parallelism)
 
### What is Hybrid Parallelism?
 
Hybrid parallelism combines two different parallelism strategies at the same time:
 
| Layer | Technology | What it does |
|-------|-----------|--------------|
| **Outer layer** | MPI (`mpi4py`) | Splits the workload across physical processors |
| **Inner layer** | Node.js workers (data parallelism) | Each processor runs its assigned chunk sequentially |
 
The result is that multiple processors work on different slices of the data simultaneously — each independently validating VCs and sending blockchain transactions.
 
---
 
### How the Code Works
 
#### mpi_run.py — the MPI coordinator
 
```python
comm = MPI.COMM_WORLD
rank = comm.Get_rank()   # which processor am I? (0 or 1)
size = comm.Get_size()   # how many processors total? (2)
 
TOTAL = 500
chunk = math.ceil(TOTAL / size)   # 250 items per processor
 
start_idx = rank * chunk          # rank 0 → 0,   rank 1 → 250
end_idx   = min(start_idx + chunk, TOTAL)  # rank 0 → 249, rank 1 → 499
```
 
Each MPI rank computes its own slice of the workload independently — no communication between ranks is needed for the actual work.
 
```python
subprocess.run(["node", "worker.js", str(start_idx), str(end_idx), str(rank)])
```
 
Each rank launches its own Node.js worker process to handle its chunk. The MPI process simply waits for that subprocess to finish.
 
```python
comm.Barrier()   # all ranks wait here until everyone is done
```
 
After all workers finish, `comm.Barrier()` synchronises the ranks. Only rank 0 then calculates and prints the timing report.
 
#### worker.js — the Node.js worker (same as data parallelism)
 
```js
const chunk = workload.slice(start, end);
for (let op of chunk) {
  await runOperation(op.opAlias, op.devAlias, op.action);
}
await waitForAllTx();
```
 
Each worker processes its assigned items one by one, batching them into groups of 50 and sending to the blockchain. This is standard data parallelism inside each MPI rank.
 
---
 
### Execution Flow
 
```
workload.json (500 items)
         │
    MPI splits it
         │
  ┌──────┴──────┐
  │             │
Rank 0       Rank 1
items 0–249  items 250–499
  │             │
worker.js    worker.js
  │             │
validate     validate
batch TX     batch TX
  │             │
  └──────┬──────┘
   comm.Barrier()
         │
   Rank 0 prints
   timing report
```
 
Both ranks run entirely in parallel — there is no coordination between them during execution, only at the barrier at the end.
 
---
 
### Performance Results
 
```
MPI PARALLEL REPORT (2 Cores)
Sequential Time :  112.000 sec
Parallel Time   :   27.242 sec
Speedup         :    4.111x
Efficiency      :  205.57%
```
 
#### Why is efficiency over 100%?
 
Efficiency is calculated as:
 
```
Efficiency = Speedup / Number of processors
           = 4.111 / 2
           = 205.57%
```
 
An efficiency above 100% means the parallel version is doing *more than twice* the work of a single sequential run in the same time. This happens here because the sequential run used a single wallet sending transactions one by one — it spent a lot of time waiting for each transaction to confirm before starting the next one. The parallel version with 2 ranks sends transactions simultaneously from both ranks at the same time, so the blockchain wait time is overlapped across both processors. The speedup is therefore super-linear: it is not just dividing the work in half, it is also eliminating idle wait time that existed in the sequential baseline.
 
In formal HPC terms this is called **super-linear speedup** and is acceptable when the sequential baseline is artificially limited by I/O bottlenecks — which is exactly the case here, since Ethereum transaction confirmation is a slow external I/O operation.
 
---
 
### Comparison: All Three Approaches
 
| | Sequential | Data Parallelism (Node.js) | Hybrid (MPI + Data) |
|---|---|---|---|
| **Workers** | 1 | 4 Node.js processes | 2 MPI ranks × 1 Node.js each |
| **Coordination** | None | `child_process.spawn` | `mpi4py` + `comm.Barrier()` |
| **Data split** | None | 4 chunks | 2 chunks (one per rank) |
| **TX sending** | One at a time | Each worker sends its own TX | Each rank sends its own TX |
| **Nonce conflict** | No | Yes (4 wallets race) | Reduced (2 wallets, 2 ranks) |
| **Time** | 112s | — | 27.24s |
| **Speedup** | 1x | — | 4.11x |
| **Best for** | Baseline measurement | Shared-memory single machine | Multi-node / multi-processor HPC |
 
---
 
### Key Lessons from Hybrid Parallelism
 
**MPI is the outer shell, not the inner logic.** The Node.js worker code did not need to change at all. MPI only controls how the workload is partitioned and when to synchronise — the actual business logic stays in Node.js.
 
**`comm.Barrier()` is essential for timing.** Without the barrier, rank 0 would print the timing report before rank 1 finishes, giving a wrong (shorter) measurement. The barrier ensures the clock stops only when all processors are truly done.
 
**Super-linear speedup is real here, not a measurement error.** The sequential baseline was I/O-bound by sequential blockchain confirmation waits. Running two parallel ranks overlapped those waits, giving a speedup greater than 2x on just 2 processors.
 
**Hybrid parallelism scales beyond a single machine.** Unlike Node.js `child_process`, MPI can distribute ranks across multiple physical machines in a cluster. This is why it is the standard approach in HPC — the same `mpi4py` script can run on 2 cores or 200 cores with no code change.
 