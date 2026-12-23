# KindleCraft

KindleCraft is Minecraft rd-132211 running full-screen on a jailbroken Kindle, with touch controls. The Linux image, Java, X11 and the game are all in one package.

## Install with KPM

    kpm add-repo https://theamyestone.github.io/repo/kpm/manifest.v2.json
    kpm update
    kpm -y install kindlecraft

Then open **KindleCraft** from the Kindle Library.

## One-file installer

`kindlecraft.sh` contains the package. Run it on the Kindle as root:

    sh kindlecraft.sh

## Links

- KPM repo: https://theamyestone.github.io/repo/kpm/manifest.v2.json
- Package: https://theamyestone.github.io/repo/kpm/packages/kindlecraft/artifacts/kindlecraft_1.0.0_kindlehf.kpkg

## Needs

- Jailbroken Kindle with KPM
- WiFi and about 2 GB free on `/mnt/us`

## Tested devices

- Kindle Colorsoft Signature Editon 32GB jailbroken with Vera
