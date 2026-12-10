# dpkg Basics  
dpkg is a package management system used in Debian Linux and in derivatives of Debian.  
Debian-based systems have two levels of package management tools:  
1. dpkg - a low-level tool which works only with **.deb** files on **local disk**.  
   its database is located at **/var/lib/dpkg**  
   dpkg knows only what is installed in the system and can work based on command line input.  
   it does not download packages, it does not know about packages stored in other directories.  
   dpkg does not know about repositories, and it does not handle or resolve dependencies.  
   dpkg can unpack the file, work on the package setup files, and record the installed package in its database. <br>  

2. apt - this is the high-level tool in Debian-based distributions.  
   unlike **dpkg**, **apt** knows about repositories, works out the dependencies, downloads the **.deb** files, and hands over the installation task to **dpkg**. <br>


For this module, I have downloaded the **net-tools** package which is **not** available, by default, on my Ubuntu Server 24.04. I wanted to use the **ifconfig** tool
which has been replaced by the **ip** tool. <br>  
<img width="1250" height="719" alt="Screenshot From 2026-11-19 11-26-05" src="https://github.com/user-attachments/assets/9cea5110-df94-4f69-b144-7d77f96b7396" />  
As seen in the image above, the file I downloaded is named **net-tools\_2.10-1.3\_amd64.deb**. dpkg packages are named **(packagename)\_(version)-(revision_number)\_(architecture).deb**. <br>  

I want to observe what is inside this **.deb** file and to achieve that, I need to use the **ar** archive tool - which is not available, by default, on my Ubuntu Server VM.  
The **ar** utility is part of the **binutils** package and I will install it using **apt**.  
Using the command **ar t net-tools_2.10-1.3_amd64.deb** I can list the contents of the **.deb** file and I note three files in it:  
1. debian-binary  
2. control.tar.xz  
3. data.tar.xz <br>  
<img width="689" height="135" alt="Screenshot From 2026-11-19 14-51-35" src="https://github.com/user-attachments/assets/3a214e70-42f4-4722-9f38-5748de282f9e" /> <br>  
The file **debian-binary** has the text **2.0** in it. This file tells **dpkg** which version of the **.deb** format this package uses. <br>  
<img width="704" height="277" alt="Screenshot From 2026-11-22 20-31-14" src="https://github.com/user-attachments/assets/19706c8f-f90a-44b5-b7de-5defb112a792" /> <br>  
The file **control.tar.xz** contains the metadata of the package and scripts those that **dpkg** reads and stores in its database.  
The file **data.tar.xz** contains the actual binaries that are copied to the system.  

## Downloading a source package  
To download a source package, the command is **apt-get source (package_name)**.  
However, this command did not work as such in my Ubuntu Server VM.  
On further research, I understood that for that command to work, I need to enable **deb-src** "source repositories" in the list of source queried by **apt**.  
To achieve that, using elevated privileges, I must open the file **/etc/apt/sources.list.d/ubuntu.sources**.  
Then I must include **deb-src** in the **Types** for both the block of text present in this file: as shown in the image below <br>  
<img width="1050" height="273" alt="image" src="https://github.com/user-attachments/assets/b1ecdf3b-d630-47db-a46a-9ef5e3bc0518" />
Then run the command **sudo apt update** to refresh the repositories.  
Now executing the command **apt-get source net-tools** downloads the source packages for **net-tools**.  

### Contents of a source package  
The **net-tools** source package I downloaded consists of three files:  
1. net-tools_2.10-0.1ubuntu4.4.debian.tar.xz  
2. net-tools_2.10-0.1ubuntu4.4.dsc  
3. net-tools_2.10.orig.tar.xz <br>  

The file **net-tools_2.10.orig.tar.xz** is the source code as published by the developers of the package - also known as **upstream** package.  
The file **net-tools_2.10-0.1ubuntu4.4.debian.tar.xz** contains Debian and Ubuntu's changes and instructions to build from the **upstream** source code package.  
The file **net-tools_2.10-0.1ubuntu4.4.dsc** is the **Debian Source Control** file which has information about the other two archives (tarballs), what they do, and ensure their file integrity.  

The **upstream** source code tarball and the ubuntu.debian tarball could have been published/updated at different times. <br>  
<img width="889" height="522" alt="Screenshot From 2026-11-23 08-14-12" src="https://github.com/user-attachments/assets/d9a6d2ef-ec74-42e0-89d3-2d5ae1750858" />  
The image above shows that the source code was published earlier and the ubuntu.debian file was re-published much later - denoted by the **modify** time.  

## dpkg -l and dpkg -s commands  
The command **dpkg -l btop** lists the package **btop** and its state and other details in a concise format. Without an argument, the command would list all packages and their states. <br>  
<img width="1256" height="190" alt="image" src="https://github.com/user-attachments/assets/e05fa700-8ab9-4066-ab03-1a3d6c03cda0" />  
The command **dpkg -s btop** provides more information about a package such as - Status, Architecture, Version, Description, and so on in an elaborate manner. <br>  
<img width="952" height="699" alt="image" src="https://github.com/user-attachments/assets/a431289f-9fe6-4230-b3e9-57cce25524f0" />  
In the case of **dpkg -l btop** the **Status** is **ii** and in the case of **dpkg -s btop** the **Status** is **install ok installed**. <br>  
The **install ok installed** is actually three columns:  
1. The first **install** is called the **Desired State** and **install** is one of the possible values for this column.  
2. The **ok** is the **Error Flag** column. The other value for this column can be **reinstreq** meaning **Reinstall Required**.  
3. The third column **installed** is the **Current State** of the package, and **installed** is one of the possible values for this column. <br>  

## dpkg -S and dpkg -L commands  
The command **dpkg -S /path-to-directory-or-file** outputs the package that owns the directory or file that was provided as an argument.  
For example, in the **/etc** directory of my Ubuntu Server VM there's a directory by the name **vmware-tools**. I did NOT install any VMware related packages
and want to find out which package owns this directory and the contents of the directory.  
Using the command **dpkg -S /etc/vmware-tools** I found out that the package **open-vm-tools** owns the directory and its contents.  
The command **dpkg -L package-name** does the above process in reverse.  
If I execute the command **dpkg -L open-vm-tools**, it lists all the directories and files the package owns; by that way I can confirm that **open-vm-tools**
own the directory **/etc/vmware-tools**.  
Image below shows the operation of both the commands <br>  
<img width="747" height="609" alt="image" src="https://github.com/user-attachments/assets/efb5656e-b2c5-4d95-bdb7-aa13f5db6d99" />  

## Installing/Upgrading and Removing packages with dpkg  
The command **dpkg -i package-name.deb** installs the package. **dpkg** does not print any success messages when the installation has been successful, but notifies error. As mentioned
earlier **dpkg** does NOT resolve dependencies by itself.  
If the installation command is executed again, **dpkg** simply overwrites the existing package.  
If the installation package is newer than the existing package, **dpkg** overwrites the existing package. <br>  
<img width="781" height="897" alt="image" src="https://github.com/user-attachments/assets/ac75dcbf-8bd7-4dd8-a0fb-9d0b0e9b4f35" />  
The image above displays the installation of the **net-tools** package using **dpkg**. I have executed the installation for the second time, and I notice the package is overwritten. This
can be noted from the **Unpacking net-tools (version) over (version)**. <br>  

The command **dpkg -r package-name** removes the package but not the configuration files(if the package comes with configuration files). The command **dpkg -P package-name** removes the package along with the configuration files(if the package originally came with configuration files). <br>  
<img width="838" height="349" alt="image" src="https://github.com/user-attachments/assets/d0287160-989b-4c27-a50e-d38ae1f08063" />  
In the image above, after removing the **net-tools** package I was hoping to see the status **rc** that is **Removed but config files remain**. However that wasn't the case.  
Since **net-tools** package does NOT have any configuration files, the package in its entirety has been removed.  
The option **-r** denotes **remove** and the option **-P** denotes **purge**.  
