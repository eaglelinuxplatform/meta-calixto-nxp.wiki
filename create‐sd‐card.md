# 1. Preparing the card:

> Insert the SD Card in your Linux host machine.

> [!NOTE]
> An SD/MMC card reader, such as a USB card reader, is required. It is used to transfer the bootloader and kernel images to initialize the partition 
  table and copy the root file system and minimum 4 GB SD/MMC Card is required.

> To identify the device node assigned to the SD/MMC card, carry out the following command:

    $ cat /proc/partitions
    major  minor  #blocks   name
     8      0   78125000    sda
     8      1   75095811    sda1
     8      2          1    sda2
     8      5    3028221    sda5
     8     32  488386584    sdc
     8     33  488386552    sdc1
     8     16    3921920    sdb
     8     18    3905535    sdb1
   
> In this above example, the device node assigned is `/dev/sdb` (a block is 1024 Bytes).

> [!NOTE]
> Make sure that the device node is correct for the SD/MMC card. Otherwise, it may damage your operating system or data on your computer.

# 1.1 Copying the full SD card image:
>
> The SD Card image ( with the extension .wic) contains U-Boot, the Linux image, device trees, and the rootfs for a 4 GB SD card.
> Carry out the following command to copy the SD card image to the SD/MMC card. Change `sdx` below to match the one used by the SD card.

    sudo dd if=<image name>.wic of=/dev/sdx bs=1M && sync


# 1.2 Partitioning the SD/MMC card:
>
> Start by running fdisk with root permissions. Use the instructions above to determine the card ID. We are using `sdx` here as an example.
>
    sudo fdisk /dev/sdx
>
> Type the following parameters (each followed by `<ENTER>`):
>
> [lists the current partitions]

    p		   

> [To delete existing partitions. Repeat this until no unnecessary partitions are reported by the 'p' command to start fresh.]

    d 		   

> [create a new partition]
    
    n 		   

> [Create a primary partition - use for both partitions]

    p 		   

> [The first partition]

    1 		   

> [Starting at offset sector]
   
    20480             

> [ending position of the first partition to be used for the boot images]

    1024000           

> [to check the partitions]

    p 
               
>

    n

>

    p

>

    2

> [starting at offset sector, which leaves enough space for the kernel, the bootloader and its configuration data] <enter> [using the default value will create a partition that extends to the last sector of the media]

    1228800 
 
>  [to check the partitions]
        
    p 		  

> [this writes the partition table to the media and fdisk exits]

    w 		   


# 1.3 Copying a bootloader image:
>
> Execute the following command to copy the U-Boot image to the SD/MMC card.

    sudo dd if=<U-Boot image> of=/dev/sdx bs=1k seek=<offset> conv=fsync

# 1.4 Copying the kernel image and DTB file

## 1.4.1 Default: VFAT partition:
>
> Format partition 1 on the card as VFAT with this command:

    sudo mkfs.vfat /dev/sdx1
>
> Mount the formatted partition with this command:

    mkdir mountpoint

>

    sudo mount /dev/sdx1 mountpoint

> Copy the zImage and *.dtb files to the mountpoint by using cp. The device tree names should match the one used by the variable specified by U-Boot. 
> Unmount the partition with this command:

    sudo umount mountpoint
	
## 1.4.2 Alternative: Pre-defined raw address:

    sudo dd if=Image-imx8qmsabreauto.bin of=/dev/sdx bs=512 seek=2048 conv=fsync
	
> The i.MX DTB image can be copied by using the copy command and copying the file to the 2nd partition or the following commands copy an i.MX DTB image to the SD/MMC card by using dd command.

    sudo dd if=zImage-imx6qp-sabresd.dtb of=/dev/sdx bs=512 seek=20480 conv=fsync

# 1.5 Copying the root file system (rootfs)

> This section describes how to load the rootfs image when the full SD card image is not used.  
> Copy the target file system to a partition that only contains the rootfs. This example uses partition 2 for the rootfs. 
> First format the partition. The file system format ext3 or ext4 is a good option for the removable media due to the built-in 
> journaling. Replace `sdx` with the partition in use in your configuration

    sudo mkfs.ext3 /dev/sdx2

Or 

    sudo mkfs.ext4 /dev/sdx2


> Copy the target file system to the partition:
 

    mkdir /home/user/mountpoint
  
>   

    sudo mount /dev/sdx2 /home/user/mountpoint


> Extract a rootfs package to a directory: for example, extract imx-image-multimedia-imx7ulpevk.tar.zst to /home/user/rootfs:


     cd /home/user/rootfs

>

     tar -jxvf imx-image-multimedia-imx7ulpevk.tar.zst


> The rootfs directory needs to be created manually.
> Assume that the root file system files are located in /home/user/rootfs as in the previous step:


    cd /home/user/rootfs

>
   
    sudo cp -a * /home/user/mountpoint
   
>

    sudo umount /home/user/mountpoint
   
>

    sync


