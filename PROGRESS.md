# Progress snapshot: house-scanning-landing (20261207)

The local checkout `~/Programming Projects/kgu-continuation/house-scanning-landing` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

house-scanning landing page: Static landing page for the house-scanning project. The app and research code live in [SamGu-NRX/house-scanning-master](https://github.com/SamGu-NRX/house-scanning-master), which mounts this separate repository as a Git submodule at `sites/landing`.



## State

- Checkout branch: `kgu-arrival-660` at `a0bd2f6835`
- Snapshot branch: `archive/progress-20261207-house-scanning-landing` (HEAD plus the uncommitted work listed below)
- Last commits:
- a0bd2f6 2026-10-08 fix: clear kgu.one's arrival dots over 660 ms instead of 320
- e0f2936 2026-10-07 Merge pull request #3 from SamGu-NRX/kgu-continuation
- 3f0ce8d 2026-10-07 fix: wait for a replacement picture still loading on the first screen
- 6a1451c 2026-10-07 fix: one readiness check at a time; wait for text where paints are not reported
- bcb7708 2026-10-07 fix: wait for the first screen an app renders; keep the click's place; shorter comment
- 56705fe 2026-10-06 fix: resume kgu.one's dots from the frame the browser held
- ce349f9 2026-10-06 fix: carry kgu.one's dot field and the click's time
- e368d35 2026-10-06 fix: no dots on a page that starts hidden, or after a stall

The working tree was clean; nothing uncommitted was captured.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone git@github.com:SamGu-NRX/house-scanning-landing.git "$HOME/Programming Projects/kgu-continuation/house-scanning-landing"
git -C "$HOME/Programming Projects/kgu-continuation/house-scanning-landing" checkout archive/progress-20261207-house-scanning-landing
```

## Thread

No T3 thread was found for this checkout.
