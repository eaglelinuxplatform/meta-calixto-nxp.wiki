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
> >To install the _repo_ utility, perform these steps:
> >   	
> > _1. Create a bin folder in the home directory._
> >

  >[!Note]
  >This step may not be needed if the _/bin_ folder already exists.

> >	
>      $ mkdir ~/bin 
>      $ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
>      $ chmod a+x ~/bin/repo
> >			
> > _2. Add the following line to the .bashrc file to ensure that the ~/bin folder is in your PATH variable._
>   		
>      $ export PATH=~/bin:$PATH
>       
> **Create a build system workspace directory.**
> >
> >      
>     $ cd /home/{USER}/                         #{USER}  -> user name of the host machine. 
>     $ mkdir calixto-yocto-bsp
>     $ cd calixto-yocto-bsp
> >      
> >      
> **The install the Calixto Linux BSP repo**
> >
>      $ repo init -u https://github.com/eaglelinuxplatform/calixto-manifest -b kirkstone -m cs-6.1.1-0.0.1.xml
> >       
> **Download the Yocto Project Layers:**
> >   
>     $ repo sync
>    	
>    	
> **Now run the script file is _install_prerequisites.sh_ to install basic packages required for building the images.**
>     
>      $ sudo ./install_prerequisites.sh 
>
      
## 2. Creating the Build directory
> >
> **Back to the _calixto-yocto-bsp_ workspace then start to build image using below commands:**
> > 
>      $ ./calixto-setup-release.sh
>     
>      $ DISTRO=poky MACHINE=imx6ull-versa{DDR} source calixto-setup-release.sh -b build        #{DDR} - 256, 512, 1024
>
 
  >[!Note]
  >Accept the EULA agreement -
  > **Do you accept the end-user license agreement [EULA] you just read?** (y/n)         
    
> **To increase threads usage:** 
> >
> > You add following to your _local.conf_ inside the _<build>/conf_ directory. 
> > Replace A and B with your wanted configuration
 
  >[!TIP]      
  > Syntax: 

> >    PARALLEL_MAKE = "-j A"
> >
> >    BB_NUMBER_THREADS = "B" 
>    
> Example:
>
>       PARALLEL_MAKE = "-j 2"
>       BB_NUMBER_THREADS = "2"
>     
## 3. Build an Image
> >
> **Enter the <build_dir>** 
> >    
>       $ cd <build_dir>
> >    
> **Excetute the calixto-yocto image**
> >      
>       $ bitbake <target>                                 #<target>  --  calixto-image-minimal
>    
> >
## 4. Output Image Location
>  
> **The images for _imx6ull-versa_ with DDR 256/512/1024 SOM will be in following directory:**
> >   
>   	$ cd calixto-yocto-bsp/<build_dir>/tmp/deploy/image/<MACHINE> 
> >
> >
## 5. Booting
> >
> **First check whether following files are in the output directory:**
>    	
>  - u-boot-dtb.imx 
>
>  - imx6ull-versa-versa{DDR}.dtb                                        
> >  #{DDR} -- 256/512/1024
>        	 	
>  - zImage 
>         
>  - rootfs.tar 
