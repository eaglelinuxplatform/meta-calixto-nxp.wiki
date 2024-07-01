## 1. Host System Requirements
>
> **Host machine running a GNU/Linux OS preferably Ubuntu 22.04**
> 
> >Ensuring the git installed in your host machine
>    
>     $ sudo apt-get install git
>    
> **Setting up the Repo utility**
>    
> >To install the “repo” utility, perform these steps:
>   	
> > ### 1. Create a bin folder in the home directory.
> 

>[!Note]  
>This step may not be needed if the `/bin` folder already exists.
	
>     $ mkdir ~/bin
>
>     $ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
>
>     $ chmod a+x ~/bin/repo
> >			
> > ### 2. Add the following line to the .bashrc file to ensure that the ~/bin folder is in your PATH variable.
>   		
>     $ export PATH=~/bin:$PATH
>       
> **Create a build system workspace directory**
> >
> >      
>     $ cd /home/{USER}/                         #{USER}  -> user name of the host machine. 
>
>     $ mkdir calixto-yocto-bsp
>
>     $ cd calixto-yocto-bsp
> >      
> >      
> **Install the Calixto Linux BSP repo**
> >
>     $ repo init -u https://github.com/eaglelinuxplatform/calixto-manifest -b kirkstone -m cs-imx-6.1.1-0.0.1.xml
> >       
> **Download the Yocto Project Layers**
> >   
>     $ repo sync
>    	   	
> **Now run the script file is `install_prerequisites.sh` to install basic packages required for building the images**
>     
>     $ sudo ./install_prerequisites.sh 
>
     
## 2. Creating the Build directory
> 
> **Back to the `calixto-yocto-bsp` workspace & select DDR size then start to build image using below commands**
>

>[!Note] 
> Choice the #{DDR} - 256, 512, 1024

       
>     $ DISTRO=poky MACHINE=imx6ull-versa{DDR} source calixto-setup-release.sh -b build_dir        
   
>[!Note] 
> Accept the EULA agreement
    
## 3. Build an Image
> 

>[!Note] 
>To use an existing Yocto build directory:
>
>     $ source setup-environment build_dir
       
> **Excetute the calixto-yocto image - `calixto-image-minimal`**
> 

>[!Note] 
>#target  --  calixto-image-minimal
   
>     $ bitbake target                                
>    

## 4. Output Image Location
>  
> **The images for _imx6ull-versa_ with DDR 256/512/1024 SOM will be in following directory:**
> >   
>     $ cd /home/{USER}/calixto-yocto-bsp/<build_dir>/tmp/deploy/image/<MACHINE> 

## 5. Booting
> >
> > First check whether following images are in the **Output Image Location** :
>  
>   | Components | Images |
>   | :--- | :--- |
>   | Example of **Bootloader** | `u-boot-sd-2022.04-r0.imx` |
>   | Example of **kernel**     | `zImage--6.1.1-r0-imx6ull-versa256-20240613142453.bin` | 
>   | Example of **dtb**        | `imx6ull-calixto-versa--6.1.1-r0-imx6ull-versa256-20240613142453.dtb` |
>   | Example of **rootfs**     | `calixto-image-minimal-imx6ull-versa256-20240613142453.rootfs.tar` |
>  

## 6. SD Card preparation
> 
> > Insert SD card to Host and run SD card preparation script. (SD Card size should be 4GB minimum).
>

>[!Note] 
> Follow the below steps:
>
> Copy the image files and then run the script `created-sdcard-boot.sh` in the **calixto-images** directory

>
> After completion of build process copy `rootfs.tar` file from `<build_dir>/tmp/deploy/image/<MACHINE>` folder to `calixto-images` folder.
>
>     $ cp calixto-image-minimal-imx6ull-versa256-{TIMESTAMP}.rootfs.tar  /home/{USER}/calixto-yocto-bsp/calixto-images/imx6ull-versa256/sdcard/rootfs.tar
>
> Enter the `calixto-images` folder in the build system workspace directory & run the `create-sdcard-boot.sh` script.
>    
>     $ cd /home/{USER}/calixto-yocto-bsp/calixto-images/imx6ull-versa256/sdcard/
> 
>     $ sudo ./create-sdcard-boot.sh
> 

## 7.**Board power up and booting**
> 
>   * Insert **SD Card** on SD card **J6** connector  
> 
>   * Connect **12V DC** power supply to **J1** connector
>
 
## 8. **Root File System Login details**
>       
>  | Root Username | root |
>  | :---: | :--: |


***
