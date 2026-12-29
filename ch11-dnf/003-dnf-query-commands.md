# DNF Query Commands

## dnf info

The command **dnf info package-name** provides information such as the Version, Release, Size, and a Description about the package.

<img width="1186" height="447" alt="dnf-info-command" src="https://github.com/user-attachments/assets/1fe19c91-faf6-49c2-806b-61d5024b798b" />

<br>

## dnf list

The command **dnf list** provides the list of **Installed Packages** followed by the list of **Available Packages**.

<img width="683" height="113" alt="dnf-list-no-option" src="https://github.com/user-attachments/assets/ccfc03f6-603f-4de4-b924-b2b86aa0cdbb" />

In the output of the **dnf list** command, a package that has been installed, for example "**yum**", is listed under "Installed Packages". However, if a newer version/release of "**yum**" 
would be available and it will be listed under **Available Packages** along with other packages that I have **NOT** installed.

<img width="1044" height="248" alt="image" src="https://github.com/user-attachments/assets/cdcf1918-30e9-4614-9c27-df4936523db5" />

I can alter the **dnf list** command according to the output I want to see:

**dnf list installed** (or) **dnf list available** (or) **dnf list updates**

The command **dnf list updates** lists only those installed packages for which **updates** are available.

### POINT TO NOTE: Applies to Rocky Linux 9.x and Rocky Linux 10.x

The term **update/updates** is a **yum** term. **dnf** uses the term **upgrade/upgrades**.

The reason I'm mentioning this is because the course material uses the term **updates** in the **dnf list** command. However the output of the command **dnf list updates** does **NOT**
read **Available Updates** instead it reads **Available Upgrades**.

The command **dnf list upgrades** gives the same output as **dnf list updates**.

<img width="795" height="148" alt="dnf list updates-and-upgrades" src="https://github.com/user-attachments/assets/a2ea85f5-6ce0-4035-81b7-ce5c8a9472bf" />

<br>

## dnf group list

The dnf command **groups** and those that have **group** in them such as **grouplist**, **groupinstall**, **groupremove**, and so on have been deprecated.

So now **group** replaces **groups**, **group list** replaces **grouplist**, **group info** replaces **groupinfo** and so on. Detailed information is available in the **man page**
for the **dnf** command under section **Group Command**.

<img width="1569" height="838" alt="man-page-group-command" src="https://github.com/user-attachments/assets/33a1d7ec-0bf4-4640-aaae-a8f8c700f425" />

The command **group list** as such provides information about **available environment groups**, **installed environment groups**, and **available groups**.

I can alter the command with "switches" to obtain what I seek; for example **dnf group list --installed**

<img width="952" height="682" alt="dnf-group-list" src="https://github.com/user-attachments/assets/3c2ccc06-f611-4000-b320-9f699cda19bf" />

As another example, I can use the command **dnf group list --available** to list the **Available Groups** and then use the command **dnf group info group-name** to find
more information about what that group delivers.

<img width="1016" height="838" alt="dnf-group-info" src="https://github.com/user-attachments/assets/d24327a3-8f83-4576-b5f9-4c45b9ea0e71" />

## provides, --requires, --whatrequires, --deplist

### provides

Let's say I have to find out **to which package** a **file** or a **command** belongs to, I can use the command **dnf provides /path/to/file/or/command**

<img width="780" height="573" alt="dnf-provides" src="https://github.com/user-attachments/assets/cfa13ddf-9445-4220-8312-69afd1199523" />

### --requires

If I have to find out what the dependencies are for a specific package to work, I can use the command **dnf repoquery --requires package-name**

<img width="787" height="372" alt="--requires-option" src="https://github.com/user-attachments/assets/630a86ab-e2f0-4386-9604-bc95331ff4ae" />

### --whatrequires

If I have to find out what are all the packages that require a specific package, I can use the command **dnf repoquery --whatrequires package-name**

For example, what are the packages that need **bash**? **dnf repoquery --whatrequires bash**

<img width="790" height="491" alt="--what-requires-option" src="https://github.com/user-attachments/assets/da1a80b3-bdfd-4a44-8fe8-4c02f4b3a6dc" />

### --deplist

The option **--deplist** is similar to the option **--requires**, but it can provide some additional information.

**--requires** tells me what the dependencies are. **--deplist** tells me what the dependencies are and which packages provide these dependencies.

<img width="808" height="682" alt="--deplist-dependency-provider" src="https://github.com/user-attachments/assets/6deee444-f188-4930-a377-3cbb475cc956" />
