# ksr9f-shift-boundary-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001609 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T21:52:33Z |
| Merkle root | `5f4943e0a83d3b18b82f6d07d673459ccd928b6f6c31fbce93264bfc7599633d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **SHIFT_BOUNDARY_CONFIRMED** |
| Files | 10 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr9f-shift-boundary-2026-12-01/`.

## Contents

- `KSR9F_DEVIATION.json`
- `KSR9F_HYPOTHESES.json`
- `KSR9F_REPORT.json`
- `KSR9F_REPORT.md`
- `KSR9F_RESULTS.json`
- `KSR9F_TAMPER.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `verify_ksr9f_offline.py`
