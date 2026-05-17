## New Design — Task Parallelism
 
### The Idea
 
In data parallelism, **the same task runs on different data**. In task parallelism, **different tasks run simultaneously** — like an assembly line where one station builds a part while another installs it at the same time.

<img width="812" height="417" alt="image" src="https://github.com/user-attachments/assets/cdb633a3-dbd6-4839-8e26-ce702e880f9f" />

 
This system has two naturally distinct tasks:
 
| Task | Responsibility |
|------|----------------|
| **Task A — Operations Worker** | VC validation, permission check, audit logging, filling the batch buffer |
| **Task B — TX Worker** | Sending batch transactions to blockchain, managing nonces |
 
```
Worker 0 (Processor 0)          Worker 1 (Processor 1)
─────────────────────           ──────────────────────
Validate VC                     Poll tx_queue.json
Check permissions               Pick up ready batch
Write audit log                 Manage nonce
Fill buffer                     Send TX
50 items → push to queue        Wait for confirmation
        │                               ▲
        └───── tx_queue.json ───────────┘
               (shared file)
```
 
Both workers run simultaneously. Worker 0 keeps validating while Worker 1 waits for blockchain confirmation — so the slow confirmation time no longer blocks the fast validation work.
 
---
 
## 3. File Structure
 
```
src/task/
├── main_task.js             # Entry point — spawns 2 workers
├── worker_operation.js      # Task A: VC validation + batching
├── worker_tx.js             # Task B: Blockchain TX sending
├── run_task_parallelism.js  # Shared logic: runOperation + sendBatchToBlockchain
├── workload.json            # Input: 500 operations
└── tx_queue.json            # Runtime: shared queue between workers
```
 
---
 
## 4. Problem 1 — Missing `getBatchQueue` Export
 
### What happened
 
On the first run, this error appeared:
 
```
SyntaxError: The requested module './run_task_parallelism.js'
does not provide an export named 'getBatchQueue'
```
 
### Why it happened
 
The import line in `worker_operation.js` listed `getBatchQueue` and `waitForAllTx`, neither of which existed in `run_task_parallelism.js`. These were leftover exports copied from the old data parallelism file that were never needed here.
 
### Fix
 
```js
// Wrong
import { runOperation, waitForAllTx, getBatchQueue } from './run_task_parallelism.js';
 
// Correct — only runOperation is needed
import { runOperation } from './run_task_parallelism.js';
```
 
---
 
## 5. Problem 2 — `REPLACEMENT_UNDERPRICED` Nonce Conflict
 
### What happened
 
The system was running but the TX Worker kept throwing:
 
```
❌ TX Failed (1): replacement fee too low
   code=REPLACEMENT_UNDERPRICED
```
 
### Why it happened
 
The TX Worker picked up multiple ready batches from the queue and called `sendBatchToBlockchain()` for each of them simultaneously. Since all calls used the same wallet, they all fetched the same nonce:
 
```
Batch-1 → getNextNonce() → 5
Batch-2 → getNextNonce() → 5  ← conflict!
Batch-3 → getNextNonce() → 5  ← conflict!
```
 
The Ethereum node accepted the first TX and rejected the rest as "replacement underpriced."
 
### Fix — Nonce Lock Chain
 
A **promise chain** called `nonceLock` was introduced in `run_task_parallelism.js`:
 
```js
let nonceLock = Promise.resolve();
let currentNonce = null;
 
export async function sendBatchToBlockchain(opDid, devDid, batch) {
  // Each new TX only starts after the previous one completes
  nonceLock = nonceLock.then(async () => {
    const nonce = await getNextNonce(wallet); // manually incremented
    const tx = await contract.logBatch(opDid, devDid, batch, { nonce, ... });
    await tx.wait();
  });
  return nonceLock;
}
```
 
Now TX calls are serialized inside the chain, but Worker 0 (operations) continues running in parallel:
 
```
Worker 0 (validate)    nonceLock chain
────────────────────   ──────────────────────────────
validate...            TX-1 → nonce=5 ⏳
validate...              (waiting for blockchain)
batch → queue          TX-1 ✅ confirmed
validate...            TX-2 → nonce=6 ⏳
validate...              (waiting for blockchain)
batch → queue          TX-2 ✅ confirmed
done ✅                TX-3 → nonce=7 ⏳ ...
```
 
Task parallelism remains intact — only the ordering inside the TX worker is serialized, not the parallelism between the two workers.
 
---
 
## 6. Problem 3 — TX Worker Exiting Early
 
### What happened
 
Worker 0 finished, wrote the sentinel to the queue, Worker 1 detected it and exited — but some transactions were still pending and their hashes never appeared in the console.
 
### Why it happened
 
In `worker_tx.js`, as soon as the sentinel was detected, `resolve()` was called immediately. The `nonceLock` chain still had pending TX that had not yet confirmed.
 
```js
// Wrong — exits as soon as sentinel is found, ignores pending TX
if (sentinelFound) {
  clearInterval(interval);
  resolve(); // ← did not wait for nonceLock to finish
}
```
 
### Fix — `flushAllTx()` Export
 
A flush function was added to `run_task_parallelism.js`:
 
```js
export async function flushAllTx() {
  await nonceLock; // waits for every chained TX to complete
  console.log(`✅ All TX flushed and confirmed.`);
}
```
 
`worker_tx.js` was updated to await this after detecting the sentinel:
 
```js
if (sentinelFound) {
  clearInterval(interval);
  console.log(`🔒 Sentinel received — waiting for all TX to confirm...`);
  await flushAllTx(); // ← all TX complete before exiting
  resolve();
}
```
 
### Final flow
 
```
Worker 0 done → write sentinel to queue
                        ↓
Worker 1: sentinel found → stop polling
                        ↓
          flushAllTx() → await nonceLock
                        ↓
          every TX hash printed to console
                        ↓
          Worker 1 exits cleanly ✅
```
 
---
 
## 7. Inter-Worker Communication — tx_queue.json
 
Communication between the two workers happens through a shared JSON file:
 
| Event | What goes into tx_queue.json |
|-------|-------------------------------|
| Batch ready | `{ ready: true, opDid, devDid, batch: [...] }` |
| Worker 0 finished | `{ done: true }` (sentinel) |
| TX dispatched | Item is removed from the queue file |
 
Worker 1 checks this file every 500ms (`POLL_INTERVAL = 500`).
 
---
 
## 8. Final Results
 
```
✅ All tasks done (Task Parallelism)
⏱️  Total Duration: 90.91 seconds
 
Worker 0 (Operations):  4.64s   ← validation was fast
Worker 1 (TX):         88.80s   ← blockchain confirmation was slow (Sepolia testnet)
```
 
<img width="1143" height="317" alt="image" src="https://github.com/user-attachments/assets/12869903-320b-469d-b435-c921f7ca97ee" />

The majority of the time was spent waiting for blockchain confirmations — this is expected on Sepolia testnet where each TX takes ~12–15 seconds to confirm and multiple batches were sent sequentially through the nonce chain. Worker 0 completed its job in 4.64s while Worker 1 handled the confirmations — this is exactly the benefit of task parallelism: validation time overlapped with TX wait time instead of being blocked by it.
 
---
 
## 9. Data Parallelism vs Task Parallelism — Comparison
 
| | Data Parallelism | Task Parallelism |
|---|---|---|
| **Workers** | 4 | 2 |
| **What each worker does** | Same task (validate + TX) | Different task (validate / TX) |
| **Data split** | Workload divided into 4 chunks | Full workload goes to Worker 0 |
| **TX sending** | Each worker sent its own TX | Only Worker 1 sends TX |
| **Nonce conflict** | Yes (4 workers racing) | No (1 TX worker, 1 chain) |
| **Blockchain wait** | Blocked validation | Validation runs in parallel |
 
---
 
## 10. Key Lessons
 
**Nonce management:** Ethereum does not support parallel transactions from a single wallet — nonce conflicts are guaranteed. The solution is either to use separate wallets per worker or build a single serialized nonce chain.
 
**Task vs Data Parallelism:** When work has clearly distinct stages with different characteristics (fast CPU-bound + slow IO-bound), task parallelism is a better fit. Here validation was fast and blockchain I/O was slow — overlapping them was the right call.
 
**Sentinel pattern:** Writing a `{ done: true }` sentinel into the shared queue is a clean and simple way for one worker to signal completion to another without any additional IPC mechanism.
 
**Promise chaining for serialization:** The `nonceLock = nonceLock.then(...)` pattern guarantees sequential execution of async calls without manually managing a queue or mutex — each new call is automatically appended to the end of the chain.


### How to Run task Parallelism:
/Documents/Masters/HPC Project/veramo-poc/src/task$ node main_task.js

 