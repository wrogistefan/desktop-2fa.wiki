# Testing & CI

desktop‑2fa is tested with full isolation, deterministic inputs, and 99%+ coverage.

---

## 🧪 Test Strategy

- CLI commands tested via subprocess  
- Vault operations tested with temp files  
- Encryption mocked for reproducibility  
- TOTP generation uses fixed timestamps  
- Edge cases and error handling covered

---

## 📦 Coverage

- 99%+ line coverage  
- 100% of CLI commands tested  
- Vault read/write paths fully exercised  
- Backup/restore verified  
- Argon2 and AES logic mocked + validated

Coverage reports available via `pytest --cov`.

---

## 🧼 Linting & Style

- **Ruff** for linting  
- **Black** for formatting  
- **Mypy** for static typing  
- **pyproject.toml** for unified config

Run locally with:

    ruff check .
    black .
    mypy .

---

## 🔁 CI Matrix

GitHub Actions runs tests on:

- Python 3.11  
- Python 3.12  
- Linux, macOS, Windows  
- Latest dependencies

All PRs and pushes trigger full test + lint workflow.

---

## 🧪 Determinism

Tests are designed to be:

- reproducible  
- isolated  
- free from system clock or entropy dependencies

This ensures long‑term reliability and contributor confidence.

---

## 🛠 Dev Setup

Install with:

    pip install -e .[dev]

Then run:

    pytest
    ruff check .
    mypy .

More details in the **Contributing** page.
