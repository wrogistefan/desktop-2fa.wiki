# desktop‑2fa — Offline, Encrypted 2FA for Your Desktop

**desktop‑2fa** is a fully offline, encrypted TOTP authenticator designed for secure workstations, VMs, servers, and air‑gapped environments.  
It stores your 2FA secrets in a local, AES‑GCM encrypted vault (with Argon2 key derivation) and generates RFC‑compliant TOTP codes directly from the command line.

No cloud.  
No phone.  
No telemetry.  
Just verifiable, local security.

---

## 🚀 Key Features

- **Encrypted vault** using AES‑GCM + Argon2  
- **Offline‑only** — no network access required  
- **RFC‑compliant TOTP** (SHA1 / SHA256 / SHA512)  
- **Simple CLI interface** (`add`, `list`, `generate`, `backup`, etc.)  
- **Deterministic, isolated tests** (99% coverage)  
- **Cross‑platform** (Linux, macOS, Windows)  
- **Zero external dependencies**

---

## 🎯 Why desktop‑2fa?

Most authenticators assume:

- you have a smartphone  
- you want cloud sync  
- you trust closed‑source apps  
- you don’t need reproducibility  
- you don’t work in restricted environments  

desktop‑2fa is built for the opposite use case:

- secure workstations  
- VMs and jump hosts  
- air‑gapped machines  
- privacy‑focused setups  
- automation and scripting  
- reproducible environments  

If you need a **local‑first, transparent, open‑source** 2FA tool — this is it.

---

## 📦 Installation

pip install desktop-2fa


More details in the **Installation** page.

---

## 📘 Documentation

- **Installation** — how to install and configure  
- **Usage** — CLI commands and examples  
- **Vault Architecture** — encryption, format, migrations  
- **Security Model** — threat model and guarantees  
- **Testing & CI** — coverage, deterministic tests  
- **Roadmap** — upcoming features  
- **Contributing** — how to help improve the project  

---

## ❤️ Support

If you find desktop‑2fa useful, you can support its development:

- Ko‑fi: https://ko-fi.com/lukaszperek  
- Buy Me a Coffee: https://buymeacoffee.com/lukaszperek

