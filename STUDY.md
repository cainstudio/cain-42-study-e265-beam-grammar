# e265-beam-grammar-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000216 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T12:57:35Z |
| Merkle root | `bc07c58a363c8820dde42ac962c8807c043cb6af3b7ee08e42b5c31abe3b6233` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e265-beam-grammar-2026-11-25/`.

## Contents

- `E265_ACCEPTANCE_REGISTRY.json`
- `E265_EXTERNAL_REVIEW_STATUS.json`
- `E265_FINAL_REPORT.md`
- `E265_LIMITATIONS.md`
- `E265_MANIFEST.json`
- `E265_NEXT_RESEARCH_PLAN.md`
- `E265_OMEGA_SEAL.json`
- `E265_PREREGISTRATION.json`
- `E265_PREREGISTRATION_FREEZE.json`
- `E265_PUBLIC_SUMMARY.md`
- `E265_RUN_REPORT.json`
- `E265_SALT_REVEALED.json`
- `E265_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e265_offline.py`
