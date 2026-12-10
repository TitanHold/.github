# Contributing to TitanHold

Thank you for your interest in contributing to TitanHold open-source projects.

## Prerequisites: Git SHA-256 Repositories

All repositories under `TitanHold` use Git's **SHA-256 object format** (64-character commit/object hashes).

- **Required Git version:** Git **2.41 or newer** (`git --version`).
- Git detects the SHA-256 object format automatically on `git clone`.
- Do not attempt to push commits from an existing SHA-1 clone into a `TitanHold` SHA-256 remote; always clone fresh from `https://github.com/TitanHold/<repo>.git`.

## Pull Request Workflow

1. Fork the target repository and create a topic branch from `main`.
2. Keep changes focused and ensure existing tests, linters, and formatting checks pass locally before opening a PR:
   - **Rust projects:** `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`
   - **Python projects:** run the repository's documented test suite (e.g., `python -m unittest discover -s tests -v`).
3. Do not commit secrets, credentials, proprietary corpora, or unverified binary blobs.
4. Reference any related issue in your PR description and explain how the change was verified.

## Licensing

Contributions are accepted under the license specified in each repository's `LICENSE` file (`Apache-2.0` or `MIT`).
