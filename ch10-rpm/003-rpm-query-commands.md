# Query Commands  

### rpm -q package-name  
To query an **rpm** database the option **-q** is used and can be combined with other query options.  
The command **rpm -r net-tools** returns the name of the **rpm** package that is installed. If no such package is found an error response is returned. <br>  
<img width="633" height="216" alt="image" src="https://github.com/user-attachments/assets/f0ec42b7-1c55-4f52-b3ee-62a36b095b14" />  

### rpm -qa package-name  
The command **rpm -qa** lists all **rpm** packages installed in the system. <br>  
<img width="725" height="544" alt="image" src="https://github.com/user-attachments/assets/483ad1bb-48f7-452d-9afa-8fc375235857" />  

### rpm -qf path-to-file  
The **-f** option enables in finding the package to which a file belongs to. The **-f** option must be combined with the Query mode option **-q**.  
The command **rpm -qf /etc/updatedb.conf** shows the name of the package that installed the **.conf** file. <br>  
<img width="725" height="98" alt="Screenshot From 2026-12-10 20-43-02" src="https://github.com/user-attachments/assets/e91f9a88-393d-4f8a-85a5-0a1e574fc7ff" />  

### rpm -ql package-name  
The **-l** option lists all the files installed by a package and is the opposite of the **-f** option. See the image below: <br>  
<img width="847" height="659" alt="image" src="https://github.com/user-attachments/assets/5afb5237-875d-432b-a55d-9704b197b75e" />  

The command **rpm -ql net-tools** lists all the files that belong to the **net-tools** package. <br>  
<img width="752" height="317" alt="Screenshot From 2026-12-10 22-16-42" src="https://github.com/user-attachments/assets/af096e9e-d65a-4e31-901e-65d68e46550c" />  

### rpm -qi package-name  
Using the option **-i**, I can find information about a package. For example the command **rpm -qi net-tools** displays information about **net-tools** <br>  
<img width="867" height="488" alt="Screenshot From 2026-12-10 22-47-27" src="https://github.com/user-attachments/assets/c43bdd47-3696-4921-a9ab-18fca13a712b" />  

### rpm -qip package-file  
The option **-p** takes a package-file as input. Combined with options **-q** and **-i**, **-p** provides information about the package from the package file and not from
the database. <br>  
<img width="1327" height="670" alt="image" src="https://github.com/user-attachments/assets/bea64a3a-2a83-4367-92f8-3d8a114f0afc" />  

### --requires and --whatprovides  
The course material discusses two options namely **--requires** and **--whatprovides** to query the dependencies of a package.  
In the **dpkg** world the command **dpkg -s package-name** would list the dependent packages under the **depends** and the **pre-depends** sections. <br>  

The commands **rpm -q --requires package-name** and **rpm -qR package-name** are the same. <br>  
<img width="774" height="560" alt="Screenshot From 2026-12-11 14-32-43" src="https://github.com/user-attachments/assets/902de2d9-3a9c-402f-9349-924991cd5fc1" />  
The results for the command, as shown in the image above, are called **capabilities** and the option **--whatprovides** tells us which package provides this capability. <br>  

For example: **libc.so.6()(64bit)** is a **capability** and the command **rpm -q --whatprovides libc.so.6()(64bit)** tells us which **package** provides this capability. <br>  
<img width="637" height="123" alt="Screenshot From 2026-12-11 14-48-44" src="https://github.com/user-attachments/assets/61a9f1ac-87a2-47ae-9622-1c031ddf131c" />  
The image above displays the command and the package that provides the capability.  
