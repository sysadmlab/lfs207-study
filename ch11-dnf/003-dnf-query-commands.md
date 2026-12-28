# DNF Query Commands

## dnf info

The command **dnf info package-name** provides information Version, Release, Size, and a Description about the package.

<img width="1186" height="447" alt="dnf-info-command" src="https://github.com/user-attachments/assets/1fe19c91-faf6-49c2-806b-61d5024b798b" />

<br>

## dnf list

The command **dnf list** provides the list of **Installed Packages** followed by the list of **Available Packages**.

<img width="683" height="113" alt="dnf-list-no-option" src="https://github.com/user-attachments/assets/ccfc03f6-603f-4de4-b924-b2b86aa0cdbb" />

In the output of the **dnf list** command, a package that has been installed, for example "**yum**", is listed under "Installed Packages". However, a newer version/release of "**yum**" 
would be available and it will listed under **Available Packages** along with other packages that I have **NOT** installed.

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

## dnf grouplist

