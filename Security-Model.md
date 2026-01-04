## Security Model

`desktop-2fa` is an offline, desktop‑first TOTP manager designed for users who prioritize local control, reproducibility, and independence from cloud services and mobile devices.

---

## Threat Model

This project assumes:

- The operating system and user account are **not actively compromised**.  
- The attacker does **not** have persistent malware or root/admin access.  
- The vault file may be exposed at rest, but the **encryption password is not**.

Under these assumptions, the vault is protected using **authenticated encryption (AES‑GCM)** with a key derived from the user password using **Argon2**.  
The vault format is versioned to ensure forward compatibility and safe migrations.

---

## Design Trade-offs

`desktop-2fa` intentionally makes the following trade-offs:

### Same‑device TOTP generation
Secrets and generated TOTP codes reside on the same machine.  
This favors offline availability and usability over strict device separation.

### No cloud synchronization
All data remains local.  
There is no remote backup, sync, or recovery mechanism.

### CLI‑first interface
The primary interface is a command‑line tool, optimized for scripting, automation, and reproducible workflows.

These trade-offs are deliberate and documented.

---

## Non‑Goals

`desktop-2fa` does **not** aim to:

- provide cloud sync or multi-device accounts  
- integrate with vendor ecosystems  
- store secrets outside the local encrypted vault  
- run background services or daemons  
- replace hardware tokens or HSMs  

---

## Summary

`desktop-2fa` follows a strict offline‑only, local‑first security model.  
Secrets are stored exclusively in an encrypted vault using AES‑GCM + Argon2.  
The tool assumes a non‑compromised host and focuses on deterministic, reproducible behavior without introducing network or cloud attack surfaces.
