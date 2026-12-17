# Upgrading Linux Kernel  

One of the most important things to remember is that a **Kernel must be installed** NOT upgraded.

The Kernel files are also **rpm** packages that can be installed using the **sudo rpm -ivh packages.rpm** command.

It is a good choice to first perform a dry run using the **--test** option before installing the kernel packages.

For my Rocky Linux 10 VM there were 5 rpm packages. I found this by running the dnf command.

The five packages can be downloaded using the following command:

**dnf download kernel kernel-core kernel-modules kernel-modules-core kernel-modules-extra**

<img width="1580" height="200" alt="downloading-kernel-packages" src="https://github.com/user-attachments/assets/948bc6d1-84c0-48b0-b13a-12e7335f1db0" />

It's better to store these packages together in a separate directory because the packages sort out the dependencies among themselves.

Then I performed the dry run as shown in the image below:

<img width="1073" height="390" alt="performing-a-dry-run" src="https://github.com/user-attachments/assets/1eac8ca8-eab1-4902-b6d2-e4bfd9f5ab55" />

Since the dry run is successful, I installed the updated kernel packages and rebooted the system, as shown in the image below:

<img width="909" height="648" alt="installing-updated-kernel-packages" src="https://github.com/user-attachments/assets/018d440f-bfe4-4b0b-80c1-eb8ef85bdfed" />

After the reboot, I executed the command **uname -r** to confirm which kernel is currently loaded.

<img width="624" height="95" alt="checking-currently-loaded-kernel" src="https://github.com/user-attachments/assets/83fc6508-c131-4444-ac5d-d41234d0a455" />

### Note
From internet search I understood that it is enough to specify **.rpm** in the installation command instead of specifying one file (or) installing each file one by one.
