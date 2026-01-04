## Roadmap

This page outlines completed work and planned improvements for `desktop-2fa`.

---

## ✅ Completed

- Encrypted vault using **AES‑GCM** with **Argon2** key derivation  
- Core CLI commands: **add**, **list**, **generate**, **backup**, **restore**  
- Deterministic, isolated test suite  
- PyPI packaging  
- Extensive test coverage for all critical components (vault, crypto, CLI). Non‑critical branches are intentionally not forced to 100%.  
- Cross‑platform support (Linux, macOS, Windows)  
- Zero external dependencies  
- Stable vault format with versioning  
- Reproducible builds and predictable CLI behavior  

---

## 🔜 Planned

- **GUI** (desktop‑native, cross‑platform)  
- **QR code import** (from file or clipboard)  
- **HOTP support** (event‑based codes)  
- **Vault export** to a human‑readable format  
- **Rust backend** for performance and long‑term maintainability  
- **Plugin system** for custom workflows  
- **Localization** (PL / EN / DE)  
- **Improved onboarding** (first‑run flow, vault creation hints)  

---

## 🧪 Experimental / Ideas

These items are being explored but are not guaranteed:

- Optional hardware‑backed key derivation (TPM / Secure Enclave)  
- Minimal TUI mode (ncurses‑style)  
- Deterministic vault diffing for audits  
- Import/export compatibility with other authenticators (where safe)  

---

## 🤝 Community Feedback

Feature requests, ideas, and discussions are welcome.  
Please open an issue or start a discussion on GitHub if you want to propose something new.
