# AWI -> HTTPS · TIER-4 VERIFICATION
**Don't trust the claim. Verify the math.**

| Artifact | SHA-256 |
| :--- | :--- |
| **Bundle** `AWI_HTTPS_TIER4_BLACKBOX_BUNDLE_20261211.tar.gz` | `3ff8f8036faaadcb943945e59bd13b3538ec925a0fb81377d19b435842ffda6e` |
| **Manifest** `SHA256_MANIFEST.json` (15 files) | `6a6a38646815330082ea4c2f76c4171037a4299dc22e8bbc60789cd7d409527a` |

**Scope:** Offline black-box verification only. No private source. No signing keys. Release status: **HOLD**.

---

## 1. Check the Seal
```sh
shasum -a 256 -c AWI_HTTPS_TIER4_BLACKBOX_BUNDLE_20261211.tar.gz.sha256
tar -xzf AWI_HTTPS_TIER4_BLACKBOX_BUNDLE_20261211.tar.gz
cd AWI_HTTPS_LAYER_A_BLACKBOX_PACKET_20261211
```
**Pass:** `OK`

## 2. Run the 4 Proofs (Offline · Bash & Zsh)
```sh
python3 -m venv /tmp/awi_t4_venv && /tmp/awi_t4_venv/bin/pip install -q cryptography==44.0.0
SIG="9d34ee75fd9b3fcdb228e0719d90887ec7a6fd2ea03c68cfb6cf908d30f583265b9151051b92f0f84739d7ceaf472d29ace0a668c2ebca6bf5f20e4508485c07"
v() { /tmp/awi_t4_venv/bin/python blackbox/awi_standalone_offline_verifier.py verify-sig --pubkey-pem blackbox/AWS_KMS_ED25519_SPKI.pem "$@"; }

echo "--- 1. Valid Permit (PASS, exit 0) ---"
v --namespace awi_permit_v1 --payload-json evidence/TIER2B_LIVE_PERMIT_PAYLOAD.json --sig-hex "$SIG"; echo "EXIT=$?"

echo "--- 2. Wrong Namespace Replay (FAIL, exit 2) ---"
v --namespace awi_witness_v1 --payload-json evidence/TIER2B_LIVE_PERMIT_PAYLOAD.json --sig-hex "$SIG"; echo "EXIT=$?"

echo "--- 3. Mutated Signature (FAIL, exit 2) ---"
v --namespace awi_permit_v1 --payload-json evidence/TIER2B_LIVE_PERMIT_PAYLOAD.json --sig-hex "0${SIG#?}"; echo "EXIT=$?"

echo "--- 4. Mutated Payload (FAIL, exit 2) ---"
sed 's/perm-tier2b-20261210-001/perm-tampered/' evidence/TIER2B_LIVE_PERMIT_PAYLOAD.json > /tmp/awi_t4_bad.json
v --namespace awi_permit_v1 --payload-json /tmp/awi_t4_bad.json --sig-hex "$SIG"; echo "EXIT=$?"

rm -rf /tmp/awi_t4_venv /tmp/awi_t4_bad.json
```

| Test | Expected |
| :--- | :--- |
| **1. Valid Permit (`awi_permit_v1`)** | `"verified": true` · exit `0` |
| **2. Wrong Namespace (`awi_witness_v1`)** | `"verified": false` · exit `2` |
| **3. Mutated Signature** | `"verified": false` · exit `2` |
| **4. Mutated Payload** | `"verified": false` · exit `2` |

## 3. Record Your Verdict
Return your signed result for `3ff8f8036faaadcb943945e59bd13b3538ec925a0fb81377d19b435842ffda6e`:
- **Verdict:** `SUPPORTED` / `REFUTED` / `CONFLICTED`
- **Falsification Findings:** Exact command + output.

**AWI Research Lab** · awiresearch.com · davramirez.com
