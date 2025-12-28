# Installation

desktop‑2fa is available on PyPI and works on Linux, macOS, and Windows.

## 📦 Install from PyPI

The recommended way to install:

pip install desktop-2fa


This installs the `d2fa` command globally.

## 🧪 Optional: Install in a Virtual Environment

python3 -m venv .venv
source .venv/bin/activate   # Linux/macOS
.venv\Scripts\activate      # Windows

pip install desktop-2fa


## 🔐 Vault Location

By default, desktop‑2fa stores its encrypted vault here:

- **Linux/macOS:** `~/.local/share/desktop-2fa/vault.bin`
- **Windows:** `%APPDATA%\desktop-2fa\vault.bin`

You can override this with:
d2fa --vault /path/to/custom-vault.bin


## 🛠 Development Setup

git clone https://github.com/wrogistefan/desktop-2fa
cd desktop-2fa
pip install -e .[dev]


This installs dev tools (Ruff, Black, Mypy, pytest) and enables local development.

More details in the **Usage** and **Vault Architecture** pages.


