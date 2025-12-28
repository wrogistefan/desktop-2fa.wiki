# Security Model

desktop‑2fa is designed for environments where security, reproducibility, and local control matter most.

---

## 🛡 Threat Model

desktop‑2fa protects against:

- unauthorized access to stored TOTP secrets  
- tampering with vault contents  
- brute‑force attacks on vault password  
- accidental exposure via cloud sync or telemetry

It does **not** protect against:

- compromised host system  
- clipboard sniffing  
- shoulder surfing  
- malicious vault password reuse

---

## 🔐 Cryptographic Guarantees

- **AES‑256‑GCM** for authenticated encryption  
- **Argon2id** for password‑based key derivation  
- **Random salt + nonce** per vault  
- **GCM tag** for integrity verification  
- **No plaintext secrets** ever stored

All cryptography uses standard, audited Python libraries.

---

## 🧭 Offline‑First Philosophy

- No network access  
- No cloud sync  
- No telemetry  
- No external dependencies  
- No automatic updates

Your secrets stay local — always.

---

## 🔍 Vault Integrity

Every vault read operation verifies:

- correct header and version  
- valid Argon2 parameters  
- successful decryption  
- matching GCM tag

If any check fails, the vault is rejected.

---

## 🔒 Password Handling

- Password is never stored  
- Key is derived via Argon2id  
- Vault unlock requires correct password  
- Brute‑force attempts are rate‑limited by Argon2 cost

---

## 🧪 Test Isolation

- All tests run in temp directories  
- No real vaults are touched  
- Encryption is mocked for reproducibility  
- TOTP generation uses fixed timestamps

This ensures safe, deterministic testing.

---

## ✅ Summary

desktop‑2fa is built for:

- secure workstations  
- air‑gapped environments  
- reproducible setups  
- CLI‑driven workflows  
- users who value transparency and control

More details in the **Vault Architecture** and **Testing & CI** pages.
