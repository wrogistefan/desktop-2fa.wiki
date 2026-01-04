## Vault Architecture

The vault is a compact, versioned, encrypted file that stores all TOTP entries.  
It is designed for long‑term stability, reproducibility, and offline operation.

---

## Encryption

The vault uses modern, authenticated encryption:

- **AES‑256‑GCM** — provides confidentiality + integrity  
- **Argon2id** — password‑based key derivation  
- **Random 256‑bit salt** — unique per vault  
- **Random 96‑bit nonce** — unique per encryption operation  

AES‑GCM ensures that vault contents cannot be modified without detection.  
Argon2id protects against brute‑force attacks and GPU cracking.

---

## File Structure

The vault file contains:

1. **Header**
   - Magic bytes: `D2FA`
   - Vault format version
   - Argon2 parameters:
     - time cost  
     - memory cost  
     - parallelism  
   - Salt (256‑bit)

2. **Encrypted payload (AES‑GCM)**
   - List of TOTP entries
   - Each entry includes:
     - issuer  
     - account name  
     - Base32 secret  
     - algorithm (SHA1 / SHA256 / SHA512)  
     - digits  
     - period  
   - Authentication tag (GCM)

The payload is encoded as structured JSON before encryption.  
No plaintext metadata is stored outside the encrypted region.

---

## Migrations

The vault format is versioned.  
When a new version introduces changes, the CLI performs a safe migration:

- old vault is decrypted  
- data is transformed  
- new vault is written using the updated format  
- the previous vault is preserved until the new one is confirmed valid  

This ensures forward compatibility and prevents data loss.

---

## Determ