# Phase 8 — MPI with Blockchain (Star Result ⭐)

**Files:** `src/sequential_with_chain.py`, `src/mpi_with_chain.py`, `src/blockchain_logger.py`  
**Contract:** `0xac5ecdfcf11bbdfb760e094216a7751ee9788730` (Ethereum Sepolia)  
**Key insight:** Separate wallet per MPI rank = no nonce conflicts = genuine parallel TX

---

## Why 500 ops (not 50,000)?

Blockchain benchmark uses 500 ops (10 TX batches) instead of 50,000 because:
```
50,000 ops → 921 TX batches × ~12s = ~3 hours
500 ops    → 10  TX batches × ~12s = ~2 minutes
```
The speedup *pattern* is identical — it depends on wallet parallelism, not workload size.

---

## Sequential with-chain Baseline

![Sequential with-chain](images/phase8_seq_withchain.png)

```
workload: 500 ops | mode: with-chain (real Sepolia TX)

verify time : 0.418s  (0.3%)   ← CPU work
log time    : 120.363s (99.7%) ← network wait
total time  : 120.783s

T_sequential_with_chain = 120.783s
```

**99.7% of time is blockchain wait** — the I/O bottleneck is extreme. This is why parallelising the blockchain I/O (not just the CPU verification) gives massive gains.

---

## MPI with-chain — 2 Wallets (the star result)

![MPI with-chain TX log](images/phase8_mpi_withchain_1.png)
![MPI with-chain result](images/phase8_mpi_withchain_2.png)

```
ranks=2 | each rank uses its own wallet — no nonce conflicts

Rank 0 (wallet[0] = 0x5d1a...):  verify 250 ops → 5 TX batches → ~60s
Rank 1 (wallet[1] = 0x7329...):  verify 250 ops → 5 TX batches → ~60s
                  ↕ both running simultaneously ↕

rank 0: verify=0.257s, log=59.790s, total=60.048s
rank 1: verify=0.312s, log=59.740s, total=60.053s

wall time              : 60.053s
T_sequential_with_chain: 127.301s
speedup S(2)           : 2.12x   ⭐
efficiency E(2)        : 106.0%
```

**Near-perfect speedup:** Wall time ≈ exactly half of sequential because both ranks process the same number of batches (5 each) simultaneously. The slight super-linearity (106% efficiency) comes from network variance in Sepolia confirmation times across different runs (11–14s per batch).

---

## Why separate wallets work

```
Sequential:  [TX1:12s] → [TX2:12s] → [TX3:12s] → ... → [TX10:12s]  = 120s
              (must wait for each nonce to be consumed)

MPI 2 wallets:
  Rank 0: [TX1:12s] → [TX2:12s] → [TX3:12s] → [TX4:12s] → [TX5:12s]  = 60s
  Rank 1: [TX1:12s] → [TX2:12s] → [TX3:12s] → [TX4:12s] → [TX5:12s]  = 60s
           (independent nonce sequences — no cross-rank blocking)

Wall time = max(60, 60) = 60s  →  2x speedup
```

---

## Nonce lock (within a rank)

Within each rank, a `threading.Lock` serialises TX submissions to prevent intra-rank nonce conflicts:

```python
with instance["lock"]:
    nonce = instance["nonce"]
    instance["nonce"] += 1
    # submit TX with this nonce
```

This ensures correctness (no REPLACEMENT_UNDERPRICED errors) while enabling genuine inter-rank parallelism.

---

## AccessLog Smart Contract

```solidity
contract AccessLog {
    event AccessEvaluated(
        string operatorDid, string device, string action,
        bool granted, uint256 timestamp
    );

    function logBatch(
        string[] memory operatorDids, string[] memory devices,
        string[] memory actions, bool[] memory granted
    ) public {
        for (uint i = 0; i < actions.length; i++) {
            emit AccessEvaluated(operatorDids[i], devices[i],
                                 actions[i], granted[i], block.timestamp);
        }
    }
}
```

---

## Run commands

```bash
# Sequential with-chain baseline (~2 min)
cd src && python3 sequential_with_chain.py --workload ../data/workload_small.json && cd ..

# MPI with-chain — 2 wallets (~2 min)
mpiexec -n 2 python3 src/mpi_with_chain.py --workload data/workload_small.json
```
