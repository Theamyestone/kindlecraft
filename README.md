# KindleCraft

KindleCraft is a app that lets users run Minecraft rd-132211 on jailbroken and supported Kindles using FBInk, Java and other things.

## Install with KPM

KindleCraft has two installers. The interactive installer and the standalone installer.
The diffrence between these installers are the interactive installer requires a PC and helps diagnose any errors and patches the .jar file for Minecraft correctly for your Kindle. The standalone installer installs everything directly onto the Kindle with already-patched files, java and other stuff. It's only recommended to use if your Kindle has been verified (check Tested devices).

    kpm add-repo https://theamyestone.github.io/repo/kpm/manifest.v2.json
    kpm update
    
    kpm -y install kindlecraft

    kpm -y install kindlecraft-standalone

Standalone:
Open **KindleCraft** from the Kindle Library.

## Links

- KPM repo: https://theamyestone.github.io/repo/kpm/manifest.v2.json
- Package: https://theamyestone.github.io/repo/kpm/packages/kindlecraft/artifacts/kindlecraft_1.0.0_kindlehf.kpkg

## Needs

- Jailbroken Kindle with KPM
- WiFi and about 2 GB free on `/mnt/us`
- Must have rd-132211.jar if using interactive setup (please don't go ahead and download from a sketchy link. I recommend you use (Prism Launcher)[prismlauncher.org) and get the files in the installation folder. Just pls dont download on those sketchy links)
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
