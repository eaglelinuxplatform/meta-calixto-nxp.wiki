# Flashing the eMMC

This page describes how to flash the bootloader and root filesystem image into the on-board eMMC of an NXP i.MX board using the NXP Universal Update Utility (UUU).

## 1. Prerequisites

### <ins>Host Requirements</ins>

| Hosts   | Operating system	   |
|---------|------------------------|	
|Windows  | Windows 10 or later    |
|Ubuntu   | Ubuntu 20.04 or later  |

### <ins>Required Files</ins>

| File               | 	Description                                   |
|--------------------|------------------------------------------------|	
|    Bootloader      | Bootloader image for the machine               |
|`<rootfs>.wic.zst`  | Root filesystem disk image for the machine.    |

> [!NOTE]
> Refer to the respective board's wiki page to obtain the correct `Bootloader` and `<rootfs>.wic.zst` images for your machine.

## 2. Install UUU Tool

>The eMMC flashing procedure requires the NXP Universal Update Utility (UUU). 
Releases are available on the [NXP UUU release page](https://github.com/nxp-imx/mfgtools/releases).

<ins>**Windows Host**</ins>

Open the release page, expand **Assets**, and download `uuu.exe`.

<ins>**Ubuntu Host**</ins>

Install UUU using one of the following methods.

**Method 1: Install from the Ubuntu package repository:**

```
   sudo apt-get install uuu
   ```

**Method 2: Download the prebuilt binary**

1. Open the release page, expand **Assets**, and download the Linux binary `uuu`.
2. Make the file executable:

```
   chmod +x uuu
   ```
Verify the installation:

```
   uuu -h
   ```

> If the installation is successful, the command displays the UUU help menu, including the version information, usage syntax, command-line options and supported targets.

## 3. Prepare the Board

>These steps are the same for Windows and Ubuntu hosts.

1. Power off the board and remove the SD card from the card slot.
2. Set the board into Serial Download mode.

> [!NOTE]
> Refer to the machine’s Hardware User Manual for the Serial Download Mode boot settings and to identify the USB port of the board that supports this mode.

3. Power on the board.
4. Connect the board to the host PC using the USB cable, on the USB port that supports Serial Download Mode.
5. To view the flash logs, the serial debug connector can also be connected.


## 4. Flash the eMMC

**<ins>Windows Host</ins>**

1. Create a folder and copy the downloaded uuu.exe, `Bootloader` and `<rootfs>.wic.zst` into it.  
2. Open Command Prompt in that folder and verify that the board is detected:

   ```
      uuu.exe -lsusb
      ```

>The board is detected if it is listed in the output with its Chip name. Refer to the [Detected Chip Names](#detected-chip-names) table for the chip name of each machine.

3. Flash the eMMC using one of the following commands.

   Bootloader only:

   ```
      uuu.exe -b emmc <Bootloader>
      ```

   Bootloader and root filesystem image:

   ```
      uuu.exe -b emmc_all <Bootloader> <rootfs>.wic.zst
      ```

**<ins>Ubuntu Host</ins>**

1. Create a folder on the Ubuntu PC and copy `<Bootloader>` and `<rootfs>.wic.zst` into it. If UUU was installed using Method 2, copy the `uuu` binary into the same folder.
2. Open a terminal in that folder and verify that the board is detected:

   ```
      sudo uuu -lsusb
      ```
>The board is detected if it is listed in the output with its Chip name. Refer to the [Detected Chip Names](#detected-chip-names) table for the chip name of each machine.

3. Flash the eMMC using one of the following commands. 
   Bootloader only:

   ```
      sudo uuu -b emmc <Bootloader>
      ```

   Bootloader and root filesystem image:

   ```
      sudo uuu -b emmc_all <Bootloader> <rootfs>.wic.zst
      ```
>[!NOTE] 
> If UUU was installed using Method 2, run it from the current folder as `sudo ./uuu` instead of `sudo uuu`.
  
4. Wait until UUU reports **Success**.
<a id="detected-chip-names"></a>
### <ins>Detected Chip Names</ins>

>The `-lsusb` output lists the connected board with its chip name under **Chip** and a protocol entry such as `SDPS:` under **Pro**. The chip name for each machine is listed below.

  | Machine                      | Chip Name    |
  |------------------------------|--------------|	
  |i.MX6ULL CALIXTO TINY SOM     | MX6ULL        |
  |i.MX93 CALIXTO VERSA SOM      | MX93         |
  |i.MX8MP CALIXTO OPTIMA SOM    | MX865        |
  |i.MX95 CALIXTO OPTIMA SOM     | MX95         |

>Flashing is now complete. Proceed to the eMMC booting steps to boot the board from the eMMC.
