## Summary

<!-- Describe what this PR changes and why. -->

## Related Issue

- Closes #

## Type of Change

- [ ] Bug fix
- [ ] New feature or enhancement
- [ ] Security hardening or dependency update
- [ ] Documentation / CI / repository configuration

## Verification

<!-- List the commands run locally and their results. -->

- [ ] **Rust:** `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`
- [ ] **Python:** repository test suite (e.g., `python -m unittest discover -s tests -v` or `pytest`)
- [ ] **Static sites / scripts:** verification script (e.g., `python3 scripts/verify-site.py`)

## Security & SHA-256 Checklist

- [ ] No secrets, credentials, proprietary corpora, or unverified binary blobs added
- [ ] Changes were developed on a fresh Git SHA-256 clone (`git --version` >= 2.41)
- [ ] Any new GitHub Actions references are pinned to a full 40-character commit SHA (or 64-character SHA-256 for reusable `TitanHold/.github` workflows)
