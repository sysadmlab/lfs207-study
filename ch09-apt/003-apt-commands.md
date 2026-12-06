# Commonly used apt commands  

**sudo apt update** or **sudo apt-get update** - downloads/refreshes up-to-date Package Indexes and Contents Indexes (if apt-file is installed). <br>  
<img width="756" height="366" alt="Screenshot From 2026-12-06 16-18-39" src="https://github.com/user-attachments/assets/434bac63-5561-44f3-9456-af012d101b48" />  
**apt update** gives extra information about how many packages can beupgraded. **apt-get update** just does the job and keeps the output minimal. <br>  

**sudo apt install package** or **sudo apt-get install package** - to install the mentioned package and its dependencies. <br>  

**sudo apt remove package** or **sudo apt-get remove package** - to remove the mentioned package. Note: conf files are not removed. Dependencies are not removed. <br>  

**sudo apt purge package** or **sudo apt-get purge package** - to remove the package and the conf files. <br>  

**sudo apt upgrade** - upgrades installed packages and installs new dependencies when necessary. Does NOT remove packages. <br>  

**sudo apt-get upgrade** - upgrades installed packages. However, during upgrade, if installed packages require new dependencies - then those installed packages are "**kept back**".  
The following is an example for the "kept back" status <br>  
<img width="1648" height="716" alt="Screenshot From 2026-12-06 16-23-53" src="https://github.com/user-attachments/assets/bea042aa-c479-4bd0-b8b4-491f6bc283c5" />  
In the image above, both **apt upgrade** and **apt-get upgrade** find updates for the three packages: linux-generic, linux-image-generic, and linux-headers-generic.  
However, the new versions of these three packages depend on kernel 6.8.0-155, which comes as 7 New packages. **apt upgrade** can install them.    
**apt-get upgrade** does **NOT** install new dependencies - Hence, it has "**Kept Back**" those 3 installed packages.  
This can be confirmed from the final messages of the commands **34 upgraded, 7 newly installed** versus **31 upgraded, 0 newly installed** <br>  

**sudo apt full-upgrade** or **sudo apt dist-upgrade** or **sudo apt-get dist-upgrade** - upgrades installed packages, installs new dependencies, and removes conflicting packages. <br>  

**sudo apt autoremove** or **sudo apt-get autoremove** - removes dependencies that were automatically installed and no longer needed by any package. <br>  

**sudo apt clean** or **sudo apt-get clean** - removes the downloaded **.deb** files from the cache and frees disk space. <br>  

<img width="1284" height="251" alt="Screenshot From 2026-12-05 23-31-48" src="https://github.com/user-attachments/assets/7e531bce-b49e-4d69-8e46-9d8a122e21b9" />  
