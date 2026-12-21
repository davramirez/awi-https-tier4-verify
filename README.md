# AWI → HTTPS — Tier-4 independent black-box verification

Don't trust the claim. Verify the math.

This repository stages the December 11, 2026 frozen AWI Research Lab black-box packet for independent falsification. The owner-run dual-cloud sandbox recorded 12/12 checks; that result is not independent certification. Commercial, public production and government releases remain **HOLD**.

- Bundle: `AWI_HTTPS_TIER4_BLACKBOX_BUNDLE_20261211.tar.gz`
- SHA-256: `3ff8f8036faaadcb943945e59bd13b3538ec925a0fb81377d19b435842ffda6e`
- Manifest SHA-256 (15 files): `6a6a38646815330082ea4c2f76c4171037a4299dc22e8bbc60789cd7d409527a`
- Scope: offline signature and parser/schema verification. No live cloud testing, private source, signing keys or protected Oracle access.

## Fastest path: 20-second Fork & Run (Sigstore-attested)

1. Click **Fork** on this repository.
2. Open the **Actions** tab in your fork, enable workflows, select **Independent Tier-4 Black-Box Verification**, and click **Run workflow**.
3. The runner verifies the archive SHA-256, executes all four offline proofs (`0, 2, 2, 2`), uploads `tier4-verification-receipt.json`, and signs it via GitHub Artifact Attestations (Sigstore).
4. Click the pre-filled **Submit Verification Issue** link in the run summary to log your receipt in this repository.

Third parties can verify any fork's receipt with:

```sh
gh attestation verify tier4-verification-receipt.json -R <verifier-handle>/awi-https-tier4-verify
```

## Reproduce the four checks

Read the pinned [verifier quickstart](AWI_HTTPS_TIER4_VERIFIER_QUICKSTART_20261211.md). Use a fresh disposable directory and isolated virtual environment. Installing cryptography==44.0.0 may require network access; signature checks themselves run offline. Check the archive SHA-256 before extraction. Use unique temporary paths, do not remove any pre-existing files. Expected exit codes: 0, 2, 2, 2. Timing depends on environment; record actual timing. These checks address one signed vector and three negative controls, not full protocol security.

## Falsification

Test duplicate keys, canonicalization and Unicode, malformed hex/PEM, domain separation, signature handling, and schema/manifest consistency using local copies only. Report exact commands, output, environment and limitations. Do not test third-party infrastructure or submit live secrets.

## Submit a verdict

Open a verification report issue or a pull request adding your entry to [VERIFIERS.md](VERIFIERS.md). Use a GPG/SSH-signed commit or detached signature over a report containing the exact bundle hash and verdict when possible. GitHub account attribution alone is not a cryptographic attestation. Reports may be SUPPORTED, REFUTED, CONFLICTED or UNKNOWN. Disclose relevant conflicts of interest. Do not publish exploit details affecting live systems until coordinated disclosure. No verifier result is currently asserted.

Website: https://awiresearch.com/https/
