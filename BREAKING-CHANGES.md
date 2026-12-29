# Breaking changes (read before updating)

**`git pull` by itself does not delete your data or restart containers.**  
Your running stack keeps working until you re-apply / re-run `install.sh`.

If you installed from an **older revision** of this repo, those next steps **are not an in-place upgrade**. They can break the app or leave you on an unsupported layout. **Back up first.** Prefer a **fresh install** (new data directory) when moving to the current image.

## What changed

| Older clone | Current repo | Safe path |
|-------------|--------------|-----------|
| Build `heimdall:local` from official `php:apache` (local Dockerfile) | `lscr.io/linuxserver/heimdall:latest` | Keep the old commit **or** export bookmarks / screenshot tiles, wipe `data/`, reinstall |
| Custom entrypoint `/config` layout (Laravel storage + sqlite directly under `/config`) | LinuxServer-style `/config` tree (`www/`, `keys/`, …) | Do **not** mount old data into the new image |

## If you already have a working Heimdall

1. **Do nothing** — leave containers as they are; skip `install.sh` / `compose up` after pull.
2. Or pin the last working commit and stay there.
3. Or migrate deliberately: back up `data/`, remove it, run a **new** install from `main`, re-add links.

`install.sh` refuses to proceed when it detects old locally-built Heimdall data unless you set:

```bash
I_UNDERSTAND_THIS_IS_A_FRESH_INSTALL=yes ./manage.sh install
```

That override means you accept starting clean (or you already moved old data aside).
