# e457m-scope-certified-repair-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Scope-certified repair: exact recovery is impossible, so certify where it agrees.

| | |
|---|---|
| OMEGA seal | OMEGA-000000765 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T13:29:14Z |
| Merkle root | `45b1c1c09c5453e6e7ed84359f698aa74cbf46b523ef0079e5c6155449b39d2b` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **SCOPE_CERTIFIED_REPAIR_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e457m-scope-certified-repair-2026-11-28/`.

## Contents

- `E457M_ACCEPTANCE_REGISTRY.json`
- `E457M_DEVIATIONS.json`
- `E457M_EXTERNAL_REVIEW_STATUS.json`
- `E457M_FINAL_REPORT.md`
- `E457M_LIMITATIONS.md`
- `E457M_MANIFEST.json`
- `E457M_NEXT_PLAN.md`
- `E457M_OMEGA_SEAL.json`
- `E457M_PREREGISTRATION.json`
- `E457M_PREREGISTRATION_FREEZE.json`
- `E457M_PUBKEY.pem`
- `E457M_PUBLIC_SUMMARY.md`
- `E457M_RUN_REPORT.json`
- `E457M_SIGNED_BODY.json`
- `E457M_TAMPER_RESULTS.json`
- `E457M_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e457m_offline.py`
