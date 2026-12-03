# Advanced Packing Tool (apt)  
In the earlier Chapter, I learnt about the **dpkg** tool that can install **.deb** packages saved locally in Debian-based Linux distributions.  
I also understood that **dpkg** does NOT have an idea about anything outside the local computer -such as repositories- or can handle dependencies while installing packages.  
So, if a package requires a dependency package to be installed, **dpkg** will fail. <br> 

The Advanced Packaging Tool (**apt**) is a higher level utility for Debian-based systems and works on top of **dpkg**.  
Unlike **dpkg**, **apt** knows about repositories and can resolve dependency requirements while installing packages.  
In the **dpkg** chapter, the course material mentioned about the usage of the command **apt -f install** after the installation with **dpkg** has failed.  
Even though **apt** handles the dependencies and downloads the **.deb** files to the local machine, it calls **dpkg** to do the installation. <br>  

The main utilities are **apt**, **apt-get**, **apt-cache**. **apt-get** installs, removes, and upgrades packages; **apt-cache** is used for querying; and **apt** is the newer
interactive tool that combines the commands from both the utilities. While **apt** is enough to perform all interactive activities, **apt-get** and **apt-cache** are used in scripts.  

