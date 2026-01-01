## Security Model

desktop‑2fa is an **offline, desktop‑first TOTP manager** designed for users who
prioritize local control, reproducibility, and independence from cloud services
and mobile devices.

### Threat Model

This project assumes:
- The operating system and user account are not actively compromised.
- The attacker does not have persistent malware or root/admin access.
- The vault file may be exposed at rest, but the encryption password is not.

Under these assumptions, the vault is protected using authenticated encryption
with a user‑supplied password.

### Design Trade‑offs

desktop‑2fa intentionally makes the following trade‑offs:

- **Same‑device TOTP generation**
  Secrets and TOTP codes may reside on the same machine.
  This favors offline availability and usability over strict device separation.

- **No cloud synchronization**
  All data remains local. There is no remote backup or recovery mechanism.

- **CLI‑first interface**
  The primary interface is a command‑line tool, optimized for scripting and
  reproducible workflows.

These trade‑offs are deliberate and documented.

### Non‑Goals

desktop‑2fa does **not** aim to:
- Replace hardware security keys (e.g. YubiKey).
- Provide protection against a fully compromised operating system.
- Enforce strict multi‑device separation.
- Serve high‑risk threat models requiring audited or certified solutions.

### Summary

desktop‑2fa is intended for users who understand and accept its threat model.
It prioritizes transparency and explicit design decisions over implicit security
claims.
