## Usage

`d2fa` is a command‑line tool for managing TOTP tokens using an encrypted local vault.  
All operations are offline and require unlocking the vault with a password.

---

## Quick Start

Initialize a new vault:

```
d2fa init-vault
```

Add a TOTP entry:

```
d2fa add GitHub JBSWY3DPEHPK3PXP
```

Generate a code:

```
d2fa code GitHub
```

---

## Global Options

All commands support:

- `--password PASSWORD` — provide password directly  
- `--password-file FILE` — read password from file  
- `--help` — show help for the command  

---

## Commands

### `init-vault` — Create a New Vault

```
d2fa init-vault [--force]
```

- Creates a new encrypted vault  
- `--force` overwrites an existing vault  

Examples:

```
d2fa init-vault
d2fa init-vault --force
d2fa init-vault --password-file ~/.vault_pass
```

---

### `list` — List All Entries

```
d2fa list
```

Shows all stored TOTP entries.

---

### `add` — Add a New TOTP Entry

```
d2fa add ISSUER SECRET
```

Supports:

- interactive mode (`d2fa add`)  
- Base32 secrets  
- otpauth URLs  

Examples:

```
d2fa add GitHub JBSWY3DPEHPK3PXP
d2fa add "otpauth://totp/GitHub:user?secret=JBSWY3DPEHPK3PXP&issuer=GitHub"
```

If the vault does not exist, it is created automatically.

---

### `code` — Generate a TOTP Code

```
d2fa code NAME
```

Examples:

```
d2fa code GitHub
d2fa code "Google:personal"
```

---

### `remove` — Delete an Entry

```
d2fa remove NAME
```

---

### `rename` — Rename an Entry

```
d2fa rename OLD_NAME NEW_NAME
```

---

### `export` — Export Vault to File

```
d2fa export FILENAME
```

---

### `import` — Import Vault from File

```
d2fa import SOURCE_FILE [--force]
```

`--force` overwrites the existing vault.

---

### `backup` — Create Automatic Backup

```
d2fa backup
```

Backups are stored in the vault directory with incremental numbering.

---

## Password Management

Supported password sources:

1. interactive prompt  
2. `--password`  
3. `--password-file`  

Passwords are never stored or logged.

---

## Vault Location

Default vault path:

- Linux/macOS: `~/.desktop-2fa/vault`  
- Windows: `C:\Users\<username>\.desktop-2fa\vault`  

The vault is created automatically on first use.

---

## Common Errors

- **Invalid vault password** — wrong password  
- **Unsupported vault format** — vault from version < 0.6.0  
- **Invalid Base32 secret** — malformed TOTP secret  
- **Entry not found** — name does not exist in vault  

---

## Notes

- All operations are offline  
- Vault uses AES‑256‑GCM + Argon2  
- No cloud sync, telemetry, or network access  
- For advanced usage, see the full User Manual  
