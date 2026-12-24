# KindleCraft

KindleCraft is an app that lets users run Minecraft rd-132211 on jailbroken and supported Kindles using FBInk, Java and other things.

## Install with KPM

    kpm add-repo https://theamyestone.github.io/repo/kpm/manifest.v2.json
    kpm update

    kpm -y install kindlecraft-standalone

The installer adds **KindleCraft** to the Kindle Library. Then it starts the setup wizard in the terminal. The wizard asks you to connect the Kindle to a PC with a USB cable and copy 2 files:

1. `rd-132211.jar` → into the `minecraft` folder on the Kindle drive
2. `linux.ext3.zst` → into the top folder of the Kindle drive

Eject the Kindle after each copy. The wizard checks each file, patches the game for the Kindle screen, unpacks the Linux image and installs Java and X inside it (needs WiFi). When it says **SUCCESS**, open **KindleCraft** from the Kindle Library to play.

You can also run the wizard again at any time:

    sh /mnt/us/minecraft/setup.sh

## Links

- KPM repo: https://theamyestone.github.io/repo/kpm/manifest.v2.json
- Package: https://theamyestone.github.io/repo/kpm/packages/kindlecraft-standalone/artifacts/kindlecraft-standalone_1.0.0_kindlehf.kpkg
- Setup file 1: https://theamyestone.github.io/repo/files/rd-132211.jar
- Setup file 2: https://theamyestone.github.io/repo/files/linux.ext3.zst

## Needs

- Jailbroken Kindle with KPM
- WiFi and about 2 GB free on `/mnt/us`
- `rd-132211.jar` for the setup wizard (please don't go ahead and download from a sketchy link. I recommend you use [Prism Launcher](https://prismlauncher.org) and get the files in the installation folder. Just pls dont download on those sketchy links)
- Kindle must support connecting over USB

## Pros and cons

### Pros

- Access to Minecraft rd-132211 on a Kindle
- Easy and simple setup
- Simple touch controls
- Best if you want to build a house while on a road trip with your Kindle :)

### Cons

- Can be laggy
- Everyone will see you as that one guy who jailbroke his Kindle to play the first ever version of Minecraft

## Tested devices

- Kindle Colorsoft Signature Editon 32GB jailbroken with Vèra on firmware version 5.20.2.0.1
