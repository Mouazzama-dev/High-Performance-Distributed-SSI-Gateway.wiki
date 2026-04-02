# High-Performance Distributed SSI Gateway for Industry 5.0

## 🎯 Project Overview
This project focuses on accelerating the verification of Decentralized Identities (SSI) and Verifiable Credentials (VCs) in high-traffic industrial environments. By implementing a **Hybrid Parallel Architecture (MPI + OpenMP)**, we aim to reduce verification latency and ensure real-time human-robot collaboration.

## 🏗️ Technical Architecture
- **Inter-node Parallelism:** MPI (Message Passing Interface) for distributing credential batches across multiple nodes.
- **Intra-node Parallelism:** Multi-threading (OpenMP/Threading) for overlapping I/O-bound DID resolution and compute-bound cryptographic math.
- **Technology Stack:** Node.js (Veramo SDK), Python (mpi4py), Ubuntu, and Solidity (Sepolia).

## 📈 Current Status
- [x] Environment Setup (Ubuntu, MPI, Python Venv)
<img width="1078" height="188" alt="image" src="https://github.com/user-attachments/assets/4ca203e5-683a-4d54-be3e-10756b425915" />
<img width="1390" height="128" alt="image" src="https://github.com/user-attachments/assets/a4e40043-00ef-4033-84c6-69d43e270bb2" />
<img width="1491" height="295" alt="image" src="https://github.com/user-attachments/assets/c8cdc223-dddb-4a57-b9a6-7d37adbd94eb" />

- [ ] Phase 1: Sequential Baseline (In Progress)
Sequential Baseline & Workload Analysis

### 1. Architectural Pivot: From `did:ethr` to `did:key`
Initially, the gateway was configured to use **Sepolia Testnet (`did:ethr`)**. However, for High-Performance Computing (HPC) benchmarking, we transitioned to the **`did:key`** method.

* **Reasoning:** `did:ethr` requires external RPC calls to the Ethereum blockchain, introducing unpredictable network latency. In an HPC context, our goal is to measure the **Parallel Efficiency of Cryptographic Math**, not the speed of the internet connection.
* **Implementation:** The Veramo Agent was reconfigured using `KeyDIDProvider` and `KeyDidResolver`, allowing all cryptographic verification to execute locally on the CPU.
``
    // ✅ DID:key instead of did:ethr
    new DIDManager({
      store: new DIDStore(dbConnection),
      defaultProvider: 'did:key',
      providers: {
        'did:key': new KeyDIDProvider({
          defaultKms: 'local',
        }),
      },
    }),
``

### 2. Initial Workload Execution (100 Credentials)
We performed a baseline test using 100 Verifiable Credentials (VCs) to verify the functional integrity of the local resolver and agent configuration.

* **Status:** Successful ✅
* **Sequential Result:** 100 credentials verified in **0.016 seconds**.
* **Observation:** Initial testing with 100 credentials showed execution times too low for meaningful parallel scaling. Since the overhead of spawning multiple MPI processes is higher than the task itself, the speedup would be negligible.
<img width="1148" height="368" alt="image" src="https://github.com/user-attachments/assets/877aabe7-2cb3-446b-bbc9-437cf216bfea" />
<img width="1150" height="272" alt="image" src="https://github.com/user-attachments/assets/9244a19e-5fbb-48f0-9dde-ac84c3566fb9" />
<img width="1150" height="272" alt="image" src="https://github.com/user-attachments/assets/9244a19e-5fbb-48f0-9dde-ac84c3566fb9" />


### 3. Scaling the Workload (5,000+ Credentials)
To provide a meaningful stress test for the **MPI** architecture, we scaled the generation to **5,000+ credentials**.

* **Objective:** To achieve a sequential execution time that allows for observable "Speedup" when distributed across 4 CPU cores.
* **HPC Concept - Amdahl's Law:** By increasing the workload size, we ensure that the parallelizable portion of the program dominates the sequential startup overhead (MPI Init), leading to a higher efficiency ratio.

---

## 📊 Current Performance Benchmarks

| Execution Mode | Workload (VCs) | Total Time (s) | Avg Time per VC |
| :--- | :--- | :--- | :--- |
| **Sequential (Baseline)** | 100 | 0.016s | 0.00016s |
| **Sequential (Scaled)** | 5,000 | *Pending* | *Pending* |
| **Parallel (MPI - 4 Cores)** | 5,000 | *In Progress* | *In Progress* |

---

## 🛠️ Implementation Progress
- [x] Environment Setup (Ubuntu, MPI, Python Venv)
- [x] Functional `did:key` Workload Generation
- [x] Sequential Baseline Measurement (100 VCs)
- [ ] **Phase 2:** MPI Master Integration (Orchestrating batch distribution)
- [ ] **Phase 3:** Hybrid Parallelism (OpenMP/Multi-threading integration)

### 📸 Environment Evidence
![Environment Setup](https://github.com/user-attachments/assets/4ca203e5-683a-4d54-be3e-10756b425915)
![Package Configuration](https://github.com/user-attachments/assets/a4e40043-00ef-4033-84c6-69d43e270bb2)
![System Readiness](https://github.com/user-attachments/assets/c8cdc223-dddb-4a57-b9a6-7d37adbd94eb)
- [ ] Phase 2: MPI Integration