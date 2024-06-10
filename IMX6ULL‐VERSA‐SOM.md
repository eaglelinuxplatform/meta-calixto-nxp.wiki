## 1. Host System Requirements
>
> **Host machine running a GNU/Linux OS preferably Ubuntu 22.04.**
> 
> >Ensuring the git installed in your host machine
>    
>     $ sudo apt-get install git
>    
> **Setting up the Repo utility**
>    
> >To install the “repo” utility, perform these steps:
> >   	
> > _1. Create a bin folder in the home directory._
> >

  >[!Note]
  >This step may not be needed if the _/bin_ folder already exists.

> >	
>     $ mkdir ~/bin 
>     $ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
>     $ chmod a+x ~/bin/repo
> >			
> > _2. Add the following line to the .bashrc file to ensure that the ~/bin folder is in your PATH variable._
>   		
>     $ export PATH=~/bin:$PATH
>       
> **Create a build system workspace directory**
> >
> >      
>     $ cd /home/{USER}/                         #{USER}  -> user name of the host machine. 
>     $ mkdir calixto-yocto-bsp
>     $ cd calixto-yocto-bsp
> >      
> >      
> **Install the Calixto Linux BSP repo**
> >
>     $ repo init -u https://github.com/eaglelinuxplatform/calixto-manifest -b kirkstone -m cs-imx-6.1.1-0.0.1.xml
> >       
> **Download the Yocto Project Layers:**
> >   
>     $ repo sync
>    	
>    	
> **Now run the script file is _install_prerequisites.sh_ to install basic packages required for building the images.**
>     
>     $ sudo ./install_prerequisites.sh 
>
      
## 2. Creating the Build directory
> >
> **Back to the _calixto-yocto-bsp_ workspace then start to build image using below commands:**
> >      
>     $ DISTRO=poky MACHINE=imx6ull-versa{DDR} source calixto-setup-release.sh -b build        #{DDR} - 256, 512, 1024
    
>[!Note]
> Accept the EULA agreement
>        
>     
## 3. Build an Image
> >
> **Set-up the environment for build** 
> >
>     $ source setup-environment <build-dir>
> >       
> **Excetute the calixto-yocto image**
> >      
>     $ bitbake <target>                                 #<target>  --  calixto-image-minimal
>    
> >
## 4. Output Image Location
>  
> **The images for _imx6ull-versa_ with DDR 256/512/1024 SOM will be in following directory:**
> >   
>     $ cd calixto-yocto-bsp/<build_dir>/tmp/deploy/image/<MACHINE> 
> >
> >
## 5. Booting
> >
> **First check whether following files with size of images are in the Output Image Location:**
>    	
>  - u-boot-dtb.imx 
>
>  - imx6ull-versa-versa{DDR}.dtb                                    #{DDR} -- 256/512/1024
>        	 	
>  - zImage 
>         
>  - rootfs.tar 

## 6. SD Card preperation
> >
> > Insert SD card to Host and run SD card preparation script. (SD Card size should be 4GB minimum)
> >

>[!Note]
> Renamed the image files & then run the script _./created-sdcard-boot.sh_ in the below following path:
>
      
>     $ cd calixto-yocto-bsp/<build_dir>/tmp/deploy/image/<MACHINE>
>
>     $ cp calixto-image-minimal-imx6ull-versa256-{TIMESTAMP}.rootfs.tar  ./rootfs.tar
>
>     $ cp u-boot-sd-2022.04-r0.imx  ./u-boot-dtb.imx
>
>     $ chmod +x create-sdcard-boot.sh
>
>     $ ./create-sdcard-boot.sh
> 
## 7.**Board power up and booting**
> 
>   - Insert SD Card on SD card connector 
> 
>   - Connect **12V DC** power supply to **J1** connector
> 
## 8. **Root File System Login details**
>       ------------------------------
>       Root Username : root 
>       Root Password : root 