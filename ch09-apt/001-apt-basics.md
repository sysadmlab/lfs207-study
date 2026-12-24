# Advanced Packaging Tool (apt)  
In the earlier Chapter, I learnt about the **dpkg** tool that can install **.deb** packages saved locally in Debian-based Linux distributions.

I also understood that **dpkg** does NOT have an idea about anything outside the local computer -such as repositories- and cannot handle dependencies while installing packages.

So, if a package requires a dependency package to be installed, **dpkg** will fail. <br>

The Advanced Packaging Tool (**apt**) is a higher level utility for Debian-based systems and works on top of **dpkg**.

Unlike **dpkg**, **apt** knows about repositories and can resolve dependency requirements while installing packages.

In the **dpkg** chapter, the course material mentioned about the usage of the command **apt -f install** to fix an installation that has failed with **dpkg**.

Even though **apt** handles the dependencies and downloads the **.deb** files to the local machine, it calls **dpkg** to do the installation.

**apt** can read the **dpkg** database located at **/var/lib/dpkg** to know what is already installed. <br>


The main utilities are **apt**, **apt-get**, and **apt-cache**. <br>

**apt-get** installs, removes, and upgrades packages.

**apt-cache** is used for querying.

**apt** is the newer interactive tool that combines **the commonly used commands** from both the utilities. <br>

<img width="1303" height="319" alt="image" src="https://github.com/user-attachments/assets/dc4508e0-ddd2-4101-81a7-a3d68e2e4a5e" />

While **apt** is enough to perform all interactive activities, **apt-get** and **apt-cache** are used in scripts. <br>


## The layers in apt  
**apt** has a set of 3 layers which work on top of **dpkg** the bottom most layer and the low-level package management utility. <br>


### APT Layer - **Sources**  
The **Source** is found in the **/etc/apt/sources.list.d/ubuntu.sources** file- as shown in the image below <br>

<img width="664" height="305" alt="image" src="https://github.com/user-attachments/assets/8fb96a84-7a99-4b88-ad92-fa9be7795826" />

The **Source** tells the address (underlined in the picture) of the repository where packages are found.

The **Source** also has **Suites** and **Components** -underlined in the image below <br>

<img width="664" height="305" alt="image" src="https://github.com/user-attachments/assets/92ec5857-e7ea-4008-ac6b-366e246c6492" />

In the first section of the **Source**, I see 3 Suites and 4 Components; In the second section there is 1 Suite and 4 Components; The architecture is **amd64**. <br>


### APT Layer - **Indexes**  
The Indexes are calculated as **Suites** x **Components** x **Architecture**. Based on this calculation, in my Ubuntu Server, I should have 16 Indexes in Total ((3x4)+(1x4)) x 1 Architecture.

The Indexes have information about the **packages** - package name, version, dependencies, filename, size, and description.  One record for every package - Like a catalogue of items.

The **Index** is located at **/var/lib/apt/lists** - as shown in the image below <br>

<img width="1404" height="472" alt="image" src="https://github.com/user-attachments/assets/4addd1b6-f8ea-464a-8d8a-dcf8c1ac515a" />


### APT Layer - **Cache**  
The **Cache** is where the **.deb** files are downloaded and kept for installation. The cache is located at **/var/cache/apt/archives**. <br>

<img width="728" height="148" alt="image" src="https://github.com/user-attachments/assets/c3250289-2160-44e6-a2df-5f1ca3fcd6b8" />


### DPKG Layer - **dpkg**  
Below the **apt** layer sits **dpkg** which is called by **apt** to do the installation, but that does NOT have sources, indexes, or cache. <br>


## Flow of events  

Action 1: When I execute the command **apt update** or **apt-get update**, the **Sources** are read and the **Indexes** are downloaded. <br>

Action 2: Then with the help of **apt search** or **apt-cache search** I can search for packages. Although I can run these commands and search for packages, from the local copy of Indexes, 
          without performing Action 1, an update refreshes the **Indexes** and provides up-to-date information. <br>
          
Action 3: Once I have found the right package, I can execute the command **apt install** or **apt-get install**. When I execute either of the commands, **apt** works out the dependencies, 
          downloads the relevant packages to the cache, verifies the packages, and calls **dpkg** to perform the installation (although **apt** keeps the control). <br>
          
Action 4: After **dpkg** has done the installation, it writes to its database located at **/var/lib/dpkg**. <br>  
After a successful installation **apt** deletes the **.deb** files in the cache, but **apt-get** keeps them.  
