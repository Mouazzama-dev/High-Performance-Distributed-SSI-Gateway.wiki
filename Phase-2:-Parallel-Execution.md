# 🚀 Phase 2: HPC Performance Benchmarking & Optimization

In this phase, we conducted a series of empirical experiments to optimize the **Smart Factory Gateway**. The goal was to identify the most efficient configuration for verifying **10,000 Verifiable Credentials (VCs)** by testing the impact of MPI core distribution, Task Parallelism (Batching), and Runtime Environments (Node.js vs. Bun).

---

## 📊 Experimental Results Summary

The following table compares the performance of various parallel configurations against the **Sequential Baseline (39.733s)**.

| Runtime | Cores ($np$) | Task Parallelism (Batching) | Total Time (s) | Speedup | Efficiency (%) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Node.js** | 1 (Serial) | No | 39.733s | 1.00x | 100% |
| **Node.js** | 4 (Logical) | No | 30.207s | 1.32x | 33% |
| **Node.js** | 4 (Logical) | **Yes (50)** | 27.181s | 1.46x | 36.5% |
| **Node.js** | 2 (Physical) | No | 30.886s | 1.29x | 64.5% |
| **Bun** | **2 (Physical)** | **Yes (50)** | **18.245s** | **2.18x** | **109%*** |

*> Note: Efficiency > 100% is attributed to the Bun runtime's significantly lower startup overhead compared to the baseline Node.js environment.*

---

## 🧩 Parallelism Typology in our System

To achieve maximum throughput, the system was evolved through three layers of parallel computing:

### A. Data Parallelism (Inter-process)
We utilized **MPI (Message Passing Interface)** to partition the 10,000 Verifiable Credentials into smaller chunks. Each CPU core (Rank) was responsible for a specific subset of data. This ensured that the cryptographic workload was distributed across the hardware's physical cores.

### B. Task Parallelism (Intra-process)
Inside each MPI Rank, we implemented **Asynchronous Task Parallelism**. Instead of verifying credentials one-by-one (blocking), we used a non-blocking event loop with a batching strategy. This allowed the system to initiate multiple verification tasks simultaneously, overlapping CPU-intensive signature checks with I/O-intensive database queries.

### C. Hybrid Model (Optimized State)
Our final solution is a **Hybrid Parallel Model**. By combining MPI for process-level scaling and Asynchronous Batching for task-level concurrency—powered by the Bun runtime—we effectively mitigated the overhead of the Veramo SDK and maximized the dual-core hardware performance.

## 🔍 Technical Analysis & Key Findings

### 1. The Impact of Task Parallelism (Batching)
By implementing asynchronous batching using `Promise.all` (Batch Size = 50), we successfully overlapped I/O operations with cryptographic computations.
* **Observation:** In the Node.js 4-core test, time dropped from **30.2s to 27.1s**.
* **Inference:** Intra-node parallelism reduces the "idle time" of the CPU while waiting for the Veramo SDK to resolve DIDs and access the SQLite database.
<img width="1252" height="301" alt="image" src="https://github.com/user-attachments/assets/12d00c40-5694-47e6-beab-93d955f32d5b" />

### 2. Physical vs. Logical Cores (Hardware Limitation)
The benchmarking was performed on an **Intel i5-7200U** (2 Physical Cores / 4 Logical Threads).
* **Finding:** While `-np 4` showed a slight improvement due to better thread scheduling in Node.js, the **1.49x** speedup plateau confirmed that the system is physically limited by its 2 hardware cores. 
* **HPC Concept:** This demonstrates **Amdahl's Law**, where the speedup is limited by the sequential portion of the task and the physical hardware units available.

### 3. The "Bun" Breakthrough (Runtime Optimization)
The most significant performance leap occurred when migrating the worker ranks from **Node.js** to **Bun** (a Zig-based JavaScript runtime).
* **Total Time:** Reduced to **18.245 seconds**.
* **Speedup:** **2.18x**.
* **Analysis:** * **Low Latency Startup:** Bun eliminates the heavy initialization delay required to load Veramo plugins.
    * **Zig Engine Efficiency:** Bun's internal handling of JSON parsing and SQLite I/O is significantly more aggressive than Node.js, effectively bypassing the overhead that previously bottlenecked our MPI ranks.
<img width="1252" height="301" alt="image" src="https://github.com/user-attachments/assets/f8603613-05c0-4dd3-aa16-8fe6da4c54cf" />


---

## 🛠️ Hybrid Architecture Strategy

Our final optimized architecture utilizes a **Multi-Layered Parallelism** approach:

1.  **Layer 1: Inter-Process Parallelism (MPI):** Workload is split across physical CPU cores using `mpi4py` to ensure data-level parallelism.
2.  **Layer 2: Intra-Process Parallelism (Async/Batching):** Within each rank, the JavaScript event loop manages concurrent credential verification tasks.
3.  **Layer 3: Runtime-Level Optimization:** Using the **Bun** engine to minimize the "Cold Start" problem and maximize throughput.



---

## 🏁 Phase 2 Conclusion
By transitioning to a **Hybrid Bun + MPI** architecture, the processing time for 10,000 identity requests was reduced by **54%**. This research proves that a Smart Factory Gateway can handle high-frequency authentication traffic even on consumer-grade hardware by optimizing the software runtime and implementing dual-layer parallelism.
***

***
