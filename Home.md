## Arch Linux ARM U-Boot for ARMv5 Marvell Kirkwood Platforms
This repository contains the modifications and additions for the distributed version of U-Boot for Marvell Kirkwood platforms supported by Arch Linux ARM.

The head of this git repository is the current release branch, tagged per release. Branches exist for the work in progress for individual systems prior to merging into the release branch. The PKGBUILDs branch contains packages to build the current individual WIP branches, while the [uboot-kirkwood](https://github.com/archlinuxarm/PKGBUILDs/tree/master/alarm/uboot-kirkwood) package contains the release version available for installation.

The primary changes include:
* Unified environment between all platforms
* ext4 filesystem and generic loading support
* Support for both zImage+dtb and uImage booting
* Boot script support via a /boot/uEnv.txt

### Supported Systems:
* Seagate [[GoFlex Home]]
* Seagate [[DockStar]]
* Marvell [[OpenRD]]

### uEnv.txt
This is a plain text file located in the /boot folder of the root filesystem, which contains U-Boot variable assignments. Usage of this file is preferred to editing the environment via serial or fw_setenv.

uEnv.txt is loaded and parsed prior to loading and booting the kernel. The `uenvcmd` variable can be declared, which will be run before loading and booting the kernel. Re-declaring variables in uEnv.txt will replace variables in the default environment.

The variable `optargs` can be set to add any extra settings to the bootargs.

Example uEnv.txt:
```
uenvcmd=run mycommand; run anothercommand
optargs=console=ttyS1,115200
````

### Best-guess Booting
The default environment for each platform includes a best-guess root filesystem booting routine. This ensures that if a SATA drive is used for storage and a USB drive for the root filesystem, that the arguments to the kernel specifying the root partition are correctly set to the right partition.