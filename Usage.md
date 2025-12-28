# Usage

desktop‑2fa provides a simple, secure CLI for managing TOTP secrets.

---

## 🔐 Initialize or Unlock Vault

When you run any command for the first time, you will be asked to set a vault password.

    d2fa list

If the vault already exists, you will be prompted to unlock it.

---

## ➕ Add a New TOTP Secret

    d2fa add

You will be prompted for:

- account name  
- issuer  
- secret (Base32)  
- algorithm (SHA1 / SHA256 / SHA512)  
- digits (6 or 8)  
- period (default: 30 seconds)

---

## 📋 List Stored Accounts

    d2fa list

Example output:

    1. github (GitHub)
    2. proton (Proton Mail)
    3. cloudflare (Cloudflare)

---

## 🔢 Generate a TOTP Code

    d2fa generate github

Example output:

    github: 123456 (valid for 27s)

You can also generate by index:

    d2fa generate 1

---

## 💾 Backup Vault

    d2fa backup backup.bin

This creates an encrypted backup of your vault.

---

## 🔄 Restore Vault

    d2fa restore backup.bin

Restores a previously backed‑up vault file.

---

## ⚙ Global Options

    --vault PATH     Use a custom vault file  
    --verbose        Show debug information  
    --help           Show help

---

## 📝 Notes

- All operations require unlocking the vault  
- No data leaves your machine  
- TOTP codes follow RFC 6238  
- Vault integrity is verified on every read  

More details in the **Vault Architecture** and **Security Model** pages.
