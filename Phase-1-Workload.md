# Phase 1 — Workload Generator

**File:** `src/generate_workload.py`  
**Output:** `data/workload.json` (50,000 ops) and `data/workload_small.json` (500 ops)

---

## What it generates

N factory operations, each carrying a full **W3C Verifiable Presentation (VP)** containing a signed **Verifiable Credential (VC)** chain:

```json
{
  "operator": "operator-marco",
  "device":   "welding-robot-09",
  "action":   "CUT",
  "vp": {
    "@context": ["https://www.w3.org/2018/credentials/v1"],
    "type": ["VerifiablePresentation"],
    "holder": "did:key:u7QFE...",
    "verifiableCredential": [
      { "type": ["VerifiableCredential", "FactoryAccessCredential"],
        "issuer": "did:key:u7QGA...",   ← Dept Admin DID
        "credentialSubject": { "id": "did:key:u7QFE...", "authorizedDevice": "welding-robot-09", "allowedActions": ["CUT", "SWITCH_ON"] },
        "proof": { "type": "Ed25519Signature2020", "proofValue": "u..." }
      },
      { "type": ["VerifiableCredential", "DepartmentAdminCredential"],
        "issuer": "did:key:u7QHD...",   ← Root CA DID
        "credentialSubject": { "id": "did:key:u7QGA...", "department": "welding-dept" },
        "proof": { "type": "Ed25519Signature2020", "proofValue": "u..." }
      }
    ],
    "proof": { "type": "Ed25519Signature2020", "proofValue": "u..." }  ← operator signed
  }
}
```

---

## 3-level trust chain

```
Root CA keypair  →  signs Dept Admin VC  →  stored in registry
Dept Admin keypair  →  signs Operator VC  →  embedded in VP
Operator keypair  →  signs VP at generation time  →  presented for verification
```

Three Ed25519 signature verifications per operation → genuinely CPU-heavy.

---

## Invalid operations (~8%)

- **4% tampered VP** — first byte of VP proof signature flipped before writing to disk. `verify_core` detects this from crypto alone (no `tampered` flag needed).
- **4% policy fail** — action set to one not in `allowedActions`. Passes crypto but fails ABAC check.

This provides realistic load variation and exercises all three result codes: `VALID`, `INVALID_CRYPTO`, `INVALID_POLICY`.

---

## DID:key encoding

```
DID = "did:key:u" + base64url(0xed01 + raw_Ed25519_public_key_bytes)
                              ↑ Ed25519 multicodec prefix (2 bytes)
```

- `0xed 0x01` = Ed25519 public key multicodec prefix
- base64url = standard Python `base64.urlsafe_b64encode()` — no custom encoding
- Fully local resolution — no network call needed

---

## Run command

```bash
# 50,000 ops (CPU benchmark)
python3 src/generate_workload.py --total 50000 --invalid-rate 0.08 --seed 42

# 500 ops (blockchain benchmark)
python3 src/generate_workload.py --total 500 --out data/workload_small.json
```

Fixed seed (42) ensures identical workload on every run → reproducible benchmarks.
