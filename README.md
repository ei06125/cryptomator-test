# Cryptomator Git Test Vault

A Cryptomator vault used for testing. The encrypted vault lives at
[`vault/cryptomater-git-test/`](vault/cryptomater-git-test/) and is unlocked/mounted
from the terminal using `cryptomator-cli`.

## System Requirements

- **macOS** (tested on Darwin / Apple Silicon).
- **[`cryptomator-cli`](https://github.com/cryptomator/cli)** `0.6.x` — unlocks and mounts the vault.
- **[1Password CLI (`op`)](https://developer.1password.com/docs/cli/)** — reads the vault passphrase.
  - Passphrase reference: `op://Personal/Cryptomator-Git-Test/password`
- **A mounter** — one of:
  - **WebDAV** (recommended here): built into macOS, no kernel extension required. This is what
    the steps below use.
  - **FUSE-T** or **macFUSE** (optional): only if you want a FUSE mount. Requires the corresponding
    library to be installed (e.g. `libfuse-t.dylib`). If not installed, use the WebDAV mounter.

List available mounters on your machine with:

```sh
cryptomator-cli list-mounters
```

## Unlock the Vault

Reads the passphrase from 1Password and mounts the vault via WebDAV. Run from the repo root:

```sh
op read "op://Personal/Cryptomator-Git-Test/password" | tr -d '\n' | \
cryptomator-cli unlock --password:stdin \
  --mounter=org.cryptomator.frontend.webdav.mount.MacAppleScriptMounter \
  vault/cryptomater-git-test &
```

The `cryptomator-cli` process must stay running — it serves the WebDAV mount. Running it in the
background (`&`) keeps the shell usable.

> **Note:** without `--volumeName`, the mount defaults to `/Volumes/null`. Prefer the cleaner
> remount below to get a sensibly named mount point.

### Cleaner remount (named mount point)

Kill any running unlock process, then relaunch with an explicit `--volumeName` so the vault mounts
at a predictable path:

```sh
pkill -f cryptomator-cli
op read "op://Personal/Cryptomator-Git-Test/password" | tr -d '\n' | \
cryptomator-cli unlock --password:stdin \
  --mounter=org.cryptomator.frontend.webdav.mount.MacAppleScriptMounter \
  --volumeName=cryptomater-git-test \
  vault/cryptomater-git-test &
```

The decrypted contents are then available at `/Volumes/cryptomater-git-test`.

## Navigate to the Vault

```sh
cd "/Volumes/cryptomater-git-test"   # or /Volumes/null if unlocked without --volumeName
ls -la
```

Or open it in Finder:

```sh
open "/Volumes/cryptomater-git-test"
```

## Lock the Vault

Stop the `cryptomator-cli` process; this unmounts the volume and re-locks the vault:

```sh
pkill -f cryptomator-cli
```

Verify it is gone:

```sh
mount | grep -i crypto   # should print nothing
```

## TODO

- [ ] Create a git repo **inside** the unlocked vault so we can track changes to the decrypted
      contents. Decide on workflow (e.g. `git init` at the mount point, what to commit, how to
      handle the mount path varying between unlocks) and document it here.
