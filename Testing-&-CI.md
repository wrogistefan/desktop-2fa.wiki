## Testing & CI

`desktop-2fa` uses a fully isolated, deterministic test suite to ensure predictable behavior across platforms and Python versions. Tests focus on correctness, security‑critical paths, and reproducibility rather than artificial 100% coverage targets.

### Test Strategy

- **CLI commands tested via subprocess**  
  Ensures real execution paths and consistent behavior across shells.

- **Vault operations tested with temporary directories**  
  No test ever touches a real user vault.

- **Encryption mocked when appropriate**  
  Allows deterministic outputs and reproducible test runs.

- **TOTP generation uses fixed timestamps**  
  Guarantees stable results independent of system time.

- **Edge cases and error handling covered**  
  Includes malformed input, missing vaults, invalid secrets, and corrupted files.

### Coverage Philosophy

The project maintains **high coverage on all critical components** (vault, crypto, CLI flows).  
Non‑critical branches (e.g., print statements, defensive fallbacks) are **intentionally not forced** to 100%, as doing so would add noise without improving security or reliability.

### Running Tests

```
pytest
```

### Linting & Style

The project uses:

- **Ruff** — linting  
- **Black**