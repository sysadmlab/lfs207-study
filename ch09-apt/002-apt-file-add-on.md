# apt-file add on  
In the **dpkg** chapter I learnt about two commands: **dpkg -S** and **dpkg -L**. The former tells which package a file belongs to, and the latter lists the files in the package.  
However, the above two commands will yield results only for packages installed in the system.  
What if I want to know to which package a file belongs to and which files are inside a package for packages that are **NOT** installed in the system?  
That's when the **apt-file** add-on comes in handy. As mentioned, **apt-file** is an **add-on** and must be installed first, and **NOT** part of the core **apt** utility.  

## Installing apt-file add-on  
The **apt-file** add-on can be installed with a simple command **sudo apt install apt-file** - as shown below <br>  
<img width="1102" height="932" alt="image" src="https://github.com/user-attachments/assets/b29abcdd-b6d9-4aa3-95e3-9b8b7ad4d87f" />  

## What apt-file does  
In addition to the **Indexes** ( I learnt in the earlier lesson: that **apt** builds Package Indexes - those that have basic information about packages) the **apt-file** 
add-on builds **Contents Index** - a catalogue of files present in each package.  
As displayed in the image below, while installing **apt-file** I was notified that the **system-wide** cache is empty and I must run the apt-file update command. <br>  
<img width="732" height="62" alt="image" src="https://github.com/user-attachments/assets/337ea842-7857-42c0-bc6a-9c9d5a98e2b1" />  
I have to execute the **sudo apt-file update** command just once after the installation of **apt-file** so that the **Contents Index** is populated. Thereafter, the **apt update**
command takes over and updates the **Contents Index**. <br>  
<img width="1080" height="357" alt="image" src="https://github.com/user-attachments/assets/3ec3149e-58ae-4200-8100-ac495e94dab8" />  

### Searching using apt-file  
I can search for an item using the **apt-file search search-string** command - for example **apt-file search ifconfig** <br>  
<img width="939" height="331" alt="image" src="https://github.com/user-attachments/assets/57e839d4-5913-4046-9f3a-8e38b21a76b9" />  
In the image above, command **apt-file search ifconfig** has returned 400+ results - anything that has the search string "ifconfig" has been returned.  
I was looking for the command **ifconfig** which is a part of the **net-tools** package and installed in the **bin/sbin** directory. So I have altered the command a bit
to return a favourable result - **apt-file search "bin/ifconfig"** <br>  
<img width="530" height="91" alt="Screenshot From 2026-12-05 18-53-41" src="https://github.com/user-attachments/assets/48c457fd-0cea-48b9-bbc0-985eeb924c28" />  
Also, I can do the reverse - I can use the command **apt-file list package-name** to list the contents of a package.  
So executing the command **apt-file list net-tools** will show me the contents of the **net-tools** package. <br>  
<img width="652" height="982" alt="image" src="https://github.com/user-attachments/assets/1d3e9b90-645d-4bd3-a808-ebf3a5fad298" />  
