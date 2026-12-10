# Red Hat Package Manager (rpm)  
Similar to **dpkg** in Debian-based distributions, **rpm** is the low-level package manager for Red Hat-based and SUSE-based family of Linux distributions. <br>  

## Naming Convention  
While package names in Debian systems are of the format - **Name**(_)**Version**-**Revision**(_)**Architecture**.**deb**, **rpm** packages take the format:
**Name**-**Version**-**Release**.**distro**.**architecture**.**rpm** <br>  
<img width="546" height="699" alt="image" src="https://github.com/user-attachments/assets/4e38ff49-c4f6-47d7-bcac-af90f9a5fd47" /> <br>  

## rpm database  
The **rpm** database is located at **/var/lib/rpm**. While this location may look similar to **dpkg** (**/var/lib/dpkg)) in Debian-based systems, the contents differ significantly.  
When I list the **dpkg** database location, I see directories and files. However when I list the **rpm** database location, I only see **sqlite** files, as shown below: <br>  
<img width="855" height="412" alt="image" src="https://github.com/user-attachments/assets/263f43b6-e05e-4943-92bb-4af8f9c84e93" />  
Further, the **rpm** database for Rocky Linux 9.8 is at /var/lib/rpm. Whereas, the **rpm** database for Rocky Linux 10.2 is at **/usr/lib/sysimage/rpm** with a **symlink** from **/var/lib/rpm**
to **/usr/lib/sysimage/rpm**.

## --dbpath  
The course material discusses about specifying an alternate path for the **rpm** database. This can be helpful to backup the current database or analyse a database copied from
another computer. </br>  
<img width="652" height="249" alt="image" src="https://github.com/user-attachments/assets/a2444b9b-5067-4224-bfe1-ee69ce89ac6c" />  
As shown in the image above, I can use the **--dbpath** option along with the **rpm** utility and query for a package, in this case **bash**.  
### Note:
Although not mentioned in the course material, through research, I found that **dpkg** also has an equivalent; the option is **--admindir**, which provides the same function. <br>  

## rpmrc file
The **rpmrc** file contains the configuration settins that the **rpm** utility read when starting up.  
The file can be found at 3 locations:<br>  
Location 1: **/usr/lib/rpm/rpmrc**  - **default**, supplied by the **rpm** package  
Location 2: **/etc/rpmrc**  - **system-wide**, done by a SysAdmin  
Location 3: **/home/user/.rpmrc** - **per-user** <br>  
In both my Rocky Linux virtual machines the file is found only at Location 1. However, if a file is found at all 3 locations, all 3 files are read and then the settings are applied as follows:  
**/usr/lib/rpm/rpmrc** is overridden by **/etc/rpmrc**. **/home/user/.rpmrc** overrides the other two.  
