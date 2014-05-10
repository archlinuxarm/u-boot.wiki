## Arch Linux ARM U-Boot for ARMv5 Marvell Kirkwood Platforms
This repository contains the modifications and additions for the distributed version of U-Boot for platforms supported by Arch Linux ARM. Branches exist for the work in progress for individual systems prior to merging into the release branch.

The primary changes include:
* Unified environment between all platforms
* ext4 filesystem and generic loading support
* Support for both zImage+dtb and uImage booting
* Boot script support via a /boot/uEnv.txt

### Supported Systems:
* Seagate [[GoFlex Home]]
* Seagate [[DockStar]]
* Marvell [[OpenRD]]