# KindleCraft

KindleCraft runs Minecraft rd-132211 full-screen on a jailbroken Kindle, with touch controls.

## Packages

Version: beta-1.0.0

KPM repo: https://theamyestone.github.io/repo/kpm/manifest.v2.json

    kpm add-repo https://theamyestone.github.io/repo/kpm/manifest.v2.json
    kpm update

- `kindlecraft` — the interactive installer. It checks your Kindle, patches the game for it, and asks you to copy 2 files from a PC over USB.
- `kindlecraft-standalone` — downloads the 2 ready-made files over WiFi, patches the game for your Kindle and sets up.

## One-file installer (kindlecraft)

`kindlecraft.sh` contains the `kindlecraft` package. Run it on the Kindle as root:

    sh kindlecraft.sh

## Tested Kindle

- Kindle Colorsoft

On other Kindles the setup asks: `KindleCraft hasn't been tested for your Kindle. Continue? [Y] Yes [N] No`

## Ready-made files

- https://theamyestone.github.io/repo/files/rd-132211.jar
- https://theamyestone.github.io/repo/files/linux.ext3.zst
