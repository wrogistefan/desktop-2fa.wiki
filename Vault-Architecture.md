# Vault Architecture

desktop‑2fa uses a secure, modern, and fully documented vault format designed for long‑term stability and reproducibility.

---

## 🔐 Encryption

The vault is encrypted using:

- **AES‑256‑GCM** for authenticated encryption  
- **Argon2id** for password‑based key derivation  
- **Random 256‑bit salt**  
- **Random 96‑bit nonce** per encryption  

AES‑GCM ensures confidentiality + integrity.  
Argon2id protects against brute‑force attacks.

---

## 📁 Vault File Structure

The vault file (`vault.bin`) contains:

1. **Header**
   - magic bytes (`D2FA`)
   - version number
   - Argon2 parameters (time, memory, parallelism)
   - salt

2. **Encrypted Payload**
   - list of TOTP entries
   - metadata
   - timestamps

3. **Authentication Tag**
   - GCM tag verifying integrity

---

## 🔄 Migrations

The vault format includes a version field, allowing:

- future upgrades  
- backward‑compatible migrations  
- safe schema evolution  

If a migration is required, desktop‑2fa performs it automatically after unlocking the vault.

---

## 🧪 Deterministic Testing

To ensure reproducibility:

- encryption is mocked in tests  
- deterministic salts/nonces are injected  
- TOTP generation uses fixed timestamps  
- filesystem operations run in isolated temp dirs  

This enables **99%+ test coverage** without compromising real‑world security.

---

## 🛡 Security Guarantees

- No cloud sync  
- No telemetry  
- No external dependencies  
- All secrets stored locally  
- Vault integrity verified on every read  

More details in the **Security Model** page.
