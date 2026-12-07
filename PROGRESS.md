# Progress snapshot: house-scanning-site-revision (20261207)

The local checkout `~/Programming Projects/house-scanning-site-revision` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

house-scanning landing page: Static landing page for the house-scanning project. The app and research code live in [SamGu-NRX/house-scanning-master](https://github.com/SamGu-NRX/house-scanning-master), which mounts this separate repository as a Git submodule at `sites/landing`.



## State

- Checkout branch: `codex/scandinavian-site` at `9e46cb5390`
- Snapshot branch: `archive/progress-20261207-house-scanning-site-revision` (HEAD plus the uncommitted work listed below)
- Last commits:
- 9e46cb5 2026-09-26 feat(site): redraw the phone around the native survey flow
- b3d3902 2026-09-26 fix: preserve playback and normalize Windows asset paths
- 30464eb 2026-09-26 feat: add native phone motion and interactive coverage study
- 50fec0b 2026-09-25 feat(site): explain home surveys with an illustrated phone demo
- 046f220 2026-09-25 chore: initialize house-scanning landing repository

The working tree was clean; nothing uncommitted was captured.

Git-ignored files that can't be rebuilt (.env files, local data) were copied to `~/MacSetup/worktree-leftovers-20261207/house-scanning-site-revision` on the Mac. They are not on GitHub or Drive.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone https://github.com/SamGu-NRX/house-scanning-landing.git "$HOME/Programming Projects/house-scanning-site-revision"
git -C "$HOME/Programming Projects/house-scanning-site-revision" checkout archive/progress-20261207-house-scanning-site-revision
```

Then copy the kept ignored files back: `cp -R "$HOME/MacSetup/worktree-leftovers-20261207/house-scanning-site-revision/." "$HOME/Programming Projects/house-scanning-site-revision/"`, and reinstall dependencies.

## Thread

No T3 thread was found for this checkout.
