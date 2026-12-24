## 1. Host System Requirements

> Yocto releases tested on Host machine versions

| Yocto     | Host           |
| --------- | -------------- |
| Wrynose | `Ubuntu 22.04` |

> Please ensure you have git installed in your host machine.

```
sudo apt-get install git
```

> Setting up the Repo utility

```
mkdir ~/bin
```

```
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
```

```
chmod a+x ~/bin/repo
```

```
export PATH=~/bin:$PATH
```

> Create a work directory

```
mkdir calixto-yocto-bsp && cd calixto-yocto-bsp
```

> Install the BSP repo

```
repo init -u https://github.com/eaglelinuxplatform/calixto-manifest.git -b wrynose -m cs-imx-6.18.20-2.0.0.xml

```

> Download the Yocto Project Layers

```
repo sync

```
> Install packages required for building the images

```
sudo ./install_prerequisites.sh 

```
## 2. Create the build directory

> [!NOTE]
> Select `DISTRO` and `MACHINE` from the table and use it in the following commands

| `distro`           | Description              |
| ------------------ | ------------------------ |
| `fsl-imx-wayland`  | Pure wayland graphics    |
| `fsl-imx-xwayland` | wayland graphics and X11 |

| `machine`          | Description                |
| ------------------ | -------------------------- |
| `imx95-calixto-optima_2gb` | i.MX95 Processor, 2GB LPDDR4x RAM, Optima SOM Family     |
| `imx95-calixto-optima_4gb` | i.MX95 Processor, 4GB LPDDR4x RAM, Optima SOM Family     |

> Configure the `distro` and `machine`. Create a build directory

```
DISTRO=<distro> MACHINE=<machine> source calixto-setup-release.sh -b build_dir
```

## 3. Build an Image

> Setup the environment

```
source setup-environment build_dir
```
> [!Note]
> Select image from the table and use it in the following commands.

| `image`          | Description                |
| ------------------ | -------------------------- |
| `calixto-image-minimal` | A small image that only allows a device to boot     |
| `calixto-image-core` | An i.MX image with i.MX test applications to be used for Wayland backends     |
| `calixto-image-multimedia` | Builds an i.MX image with a GUI without any Qt content    |
| `calixto-image-full` | Builds an open source Qt 6 image with Machine Learning features     |

> Run bitbake command to start build

```
bitbake <image>
```

## 4. Output Image Location

```
ls /home/${USER}/calixto-yocto-bsp/<build_dir>/tmp/deploy/images/<machine> 
```

## 5. Booting

| Components                | Images                      |
| ------------------------- | --------------------------- |
| Example of **Bootloader** | `imx-boot-imx95-calixto-optima_2gb-sd.bin-flash_all` |
| Example of **kernel**     | `Image--6.18.20+git0+709ac10ee3-r0-imx95-calixto-optima_2gb-20261204063042.bin`      |
| Example of **dtb**        | `imx95-calixto-optima.dtb`               |
| Example of **rootfs.tar** image     | `calixto-image-full-imx95-calixto-optima_2gb.rootfs-20261204063042.tar.zst`    |
| Example of **rootfs.wic** image     | `calixto-image-full-imx95-calixto-optima_2gb.rootfs-20261204063042.wic.zst`    |

## 6. Image Flashing

An OS image can be flashed to an SD card or eMMC based on requirement. Below given are methods to flash to respective storage devices.

### 6.1 Flashing image to SD Card
> Copy the wic.zst image in a directory. Insert the SD card into your host system and list all block devices to determine its assigned node:

```
lsblk
```
> Eg: The device node assigned is /dev/sdb (a block is 1024 Bytes).

```
zstdcat <image_name>.wic.zst | sudo dd of=/dev/sd<partition> bs=1M conv=fsync
```
> [!NOTE]
> Make sure that the device node is correct for the SD/MMC card. Otherwise, it may damage your operating system or data on your computer.
### 6.2 Flashing image to eMMC
> Follow steps in link to flash the image to eMMC

- [eMMC FLashing](https://github.com/eaglelinuxplatform/meta-calixto-nxp/wiki/flash-eMMC-storage)

## 7. Generate SDK for Application Development

### 7.1 Create the SDK

>Navigate to the working directory, follow the **Setup the Environment** steps, and run the command to create SDK.

    bitbake -c populate_sdk <YOCTO-IMAGE>

### 7.2 Install the SDK

>Execute the SDK installation script and select the appropriate installation directory. (Default: /opt/poky/).

    cd /home/${USER}/calixto-yocto-bsp/<build_dir>/tmp/deploy/sdk/
>


## 8. **Board power up and booting** ##

   > Insert SD Card on J5 connector, Connect 12V DC power supply to J1 connector, Connect USB to serial cable on serial interface J8

```
Uart settings
--------------------
Baud rate : 115200
Data bits : 8
parity    : None
Stop bits : 1
```

```
Login details
---------------------
Root Username : root 

```

Go Back to [HOME](https://github.com/eaglelinuxplatform/meta-calixto-nxp/wiki)

**Calixto Systems - 2026**
