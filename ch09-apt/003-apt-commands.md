# Commonly used apt commands  

**sudo apt update** or **sudo apt-get update** - downloads/refreshes up-to-date Package Indexes and Contents Indexes (if apt-file is installed). <br>  

**sudo apt install package** or **sudo apt-get install package** - to install the mentioned package and its dependencies. <br>  

**sudo apt remove package** or **sudo apt-get remove package** - to remove the mentioned package. Note: conf files are not removed. Dependencies are not removed. <br>  

**sudo apt purge package** or **sudo apt-get purge package** - to remove the package and the conf files. <br>  

**sudo apt upgrade** - upgrades installed packages and installs new dependencies when necessary. Does NOT remove packages. <br>  

**sudo apt-get upgrade** - upgrades installed packages. However, during upgrade, if installed packages require new dependencies - then those installed packages are "**kept back**". <br>  

**sudo apt full-upgrade** or **sudo apt dist-upgrade** or **sudo apt-get dist-upgrade** - upgrades installed packages, installs new dependencies, and removes conflicting packages. <br>  

**sudo apt autoremove** or **sudo apt-get autoremove** - removes dependencies that were automatically installed and no longer needed by any package. <br>  

**sudo apt clean** or **sudo apt-get clean** - removes the downloaded **.deb** files from the cache and frees disk space. <br>  

<img width="1284" height="251" alt="Screenshot From 2026-12-05 23-31-48" src="https://github.com/user-attachments/assets/7e531bce-b49e-4d69-8e46-9d8a122e21b9" />  
