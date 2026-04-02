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
- [ ] Phase 2: MPI Integration