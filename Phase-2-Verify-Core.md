# Phase 2 — Verification Core (CPU-bound Hot Path)

**File:** `src/verify_core.py`  
**Key function:** `verify_operation(operation, registry, root_did) → str`

---

## Why this file is the most important

Every parallelism strategy (sequential, MPI, threads, hybrid) imports and calls **exactly this one function**. Keeping all compute logic here guarantees that every benchmark measures identical computation — speedup comparisons are fair and meaningful.

---

## What verify_operation does (per operation)

```python
def verify_operation(operation, registry, root_did) -> str:
    # Step 1 — DID:key resolution (CPU: base64url decode + Ed25519PublicKey)
    op_pub_key = resolve_did_key(entry["did"])

    # Step 2 — VP proof verify (CPU: Ed25519 signature check)
    # Tampered operations are caught here — bad signature detected from crypto alone
    if not _verify_signed_doc(vp, op_pub_key):
        return RESULT_INVALID_CRYPTO

    # Step 3 — Operator VC proof verify (CPU: Ed25519)
    dept_pub_key = resolve_did_key(dept_did)
    if not _verify_signed_doc(operator_vc, dept_pub_key):
        return RESULT_INVALID_CRYPTO

    # Step 4 — Dept Admin VC proof verify (CPU: Ed25519)
    root_pub_key = resolve_did_key(root_did)
    if not _verify_signed_doc(dept_admin_vc, root_pub_key):
        return RESULT_INVALID_CRYPTO

    # Step 5 — Issuer chain integrity checks
    # Step 6 — ABAC policy: device + action authorisation
    if action not in subject.get("allowedActions", []):
        return RESULT_INVALID_POLICY

    return RESULT_VALID
```

---

## Why it's safe for parallel execution

- **No shared mutable state** — `registry` and `root_did` are read-only
- **No I/O** — pure computation
- **No side effects** — returns only a string constant
- **No locks needed** — multiple MPI ranks or threads can call it simultaneously

This is what makes the workload **embarrassingly parallel**.

---

## GIL and C extension

The Ed25519 `verify()` call is inside the `cryptography` library's C extension (OpenSSL). C extensions **release Python's GIL** during execution. Since cProfile shows 68% of time is in this call, genuine parallel execution is achieved across threads without numba.

---

## Result codes

| Code | Meaning |
|---|---|
| `RESULT_VALID` | All 3 signatures verified + policy passed |
| `RESULT_INVALID_CRYPTO` | Any signature verification failed |
| `RESULT_INVALID_POLICY` | Crypto OK but device/action not authorised |
