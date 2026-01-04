## Contributing

Contributions are welcome. `desktop-2fa` is a security‑sensitive, offline‑first project, so all changes must follow strict rules of determinism, reproducibility, and clarity.

Before opening a pull request, please make sure your changes follow the project’s core principles:

- **Offline‑only:** no network access, no sync, no telemetry, no cloud features.  
- **Deterministic behavior:** code must behave the same across platforms and environments.  
- **Minimalism:** avoid unnecessary abstractions and heavy dependencies.  
- **Security first:** changes must not weaken the vault model, encryption, or threat assumptions.  
- **Reproducibility:** tests must be isolated, deterministic, and must not touch real user vaults.

### Development setup

```
git clone https://github.com/wrogistefan/desktop-2fa
cd desktop-2fa
pip install -e .[dev]
```

Run the CLI locally:

```
desktop-2fa --help
```

### Code quality

The project uses:

- **Ruff** — linting  
- **Black** — formatting  
- **MyPy** — static typing  
- **pytest** — deterministic test suite

Run all checks locally:

```
ruff check .
black .
mypy .
pytest
```

All pull requests must pass CI before merging.

### Tests

All tests must be:

- deterministic  
- isolated  
- reproducible  
- using temporary directories  
- not interacting with real vault files  
- mocking encryption or filesystem operations when appropriate

If you add new functionality, you must add tests for it.

### Repository structure

- `desktop_2fa/` — main application code  
- `vault/` — vault logic and encryption  
- `cli/` — command‑line interface  
- `tests/` — deterministic test suite  
- `docs/` — internal documentation (if present)

### Pull request guidelines

A good PR should:

- be small and focused  
- include tests  
- update documentation if needed  
- pass all checks (lint, format, type, tests)  
- explain the reasoning behind the change  
- avoid introducing new dependencies unless strictly necessary  
- include a clear threat‑model justification for security‑related changes

### Not accepted

To keep the project aligned with its philosophy, the following will not be accepted:

- cloud sync, backup, or online accounts  
- telemetry or analytics  
- network access of any kind  
- features that weaken determinism  
- features that increase attack surface without strong justification  
- heavy UI frameworks or large dependencies

Every contribution helps keep `desktop-2fa` secure, transparent, and fully open‑source.

