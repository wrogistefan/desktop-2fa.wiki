# Contributing

Contributions to desktop‑2fa are welcome and appreciated.  
This project values clean code, reproducibility, security, and clear communication.

---

## 🤝 How to Contribute

You can contribute in several ways:

- reporting bugs  
- proposing features  
- improving documentation  
- submitting pull requests  
- reviewing existing issues and PRs  
- sharing feedback on usability and security

All contributions are reviewed with care and respect.

---

## 🐛 Reporting Issues

Before opening an issue:

1. Check if the problem already exists in Issues  
2. Include clear reproduction steps  
3. Add environment details (OS, Python version)  
4. Provide expected vs. actual behavior  
5. Attach logs or error messages if relevant

Good issue reports save everyone time.

---

## 🔧 Submitting Pull Requests

To submit a PR:

1. Fork the repository  
2. Create a feature branch  
3. Make your changes  
4. Add or update tests  
5. Run linting and type checks  
6. Submit a PR with a clear description

PRs should be:

- small and focused  
- well‑tested  
- consistent with project style  
- aligned with the roadmap

---

## 🧼 Code Style

desktop‑2fa uses:

- **Ruff** for linting  
- **Black** for formatting  
- **Mypy** for static typing  
- **pytest** for testing

Run checks locally:

    ruff check .
    black .
    mypy .
    pytest

All PRs must pass CI before merging.

---

## 🧪 Tests

Tests must be:

- deterministic  
- isolated  
- reproducible  
- free from real vault access  
- using temp directories  
- mocking encryption when needed

If you add new functionality, add tests for it.

---

## 🛠 Development Setup

Clone and install dev dependencies:

    git clone https://github.com/wrogistefan/desktop-2fa
    cd desktop-2fa
    pip install -e .[dev]

Run the full suite:

    pytest
    ruff check .
    mypy .

---

## 📐 Design Principles

desktop‑2fa follows these principles:

- local‑first  
- offline‑only  
- minimal dependencies  
- transparent architecture  
- reproducible behavior  
- secure by default  
- CLI‑first UX

Contributions should respect these foundations.

---

## 💬 Communication

Use GitHub Issues or Discussions for:

- questions  
- design proposals  
- roadmap suggestions  
- security concerns  
- general feedback

Be respectful, constructive, and clear.

---

## ❤️ Thank You

Every contribution — big or small — helps make desktop‑2fa better, safer, and more useful for everyone.
