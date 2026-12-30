# Installing, Removing, and Upgrading Packages

In this lesson the course material used the commands **dnf update**, **dnf localinstall /path/to/file.rpm**, and **dnf groupinstall**. These commands have been deprecated and replaced
by **dnf upgrade**, **dnf install /path/to/file.rpm**, and **dnf group install**.

## Installing a Package

The command to install a package is simply **sudo dnf install package-name**

<img width="1587" height="357" alt="dnf-install" src="https://github.com/user-attachments/assets/84949073-3d57-4158-86c4-31f3a199a63d" />

As shown in the image above, the user has to Press y/N to confirm whether to continue installing or abort installation.

## Installing a Package from .rpm file

To install package from file, the command is **sudo dnf install /path/to/package.rpm**

The main reason to use **dnf** to install a locally saved package instead of using **rpm -i** is because **dnf** can resolve the dependency issues.

<img width="1646" height="364" alt="dnf-install-rpm-file" src="https://github.com/user-attachments/assets/d1575b7e-9f80-4c04-acfe-9ede6f4cb7bb" />

## Removing a package

To remove a specific package, simply execute the command **sudo dnf remove package-name**

<img width="1610" height="367" alt="dnf-remove" src="https://github.com/user-attachments/assets/099c7b2c-1fd3-4c07-aee5-017b94116c85" />

## Removing dependencies

Autoremove is used to remove dependencies that were installed in the system but none of the programs now need those dependencies.

The command to perform this task is **sudo dnf autoremove**

## Installing a Group

Groups are virtual collection of packages. The command **dnf group list** will list groups and the command **dnf group info group-name** can be used to find more information
about a group.

The command **sudo dnf group install group-name** will install the packages associated with the group.

<img width="1666" height="839" alt="dnf-group-install-" src="https://github.com/user-attachments/assets/bc431028-e285-42bb-8cde-b94a32b206b4" />

<img width="793" height="528" alt="dnf-group-list" src="https://github.com/user-attachments/assets/f9f7ca3d-158c-429a-88ff-165615026c7c" />

## Removing a Group

A group and its packages can be removed using the command **sudo dnf group remove group-name**

<img width="1602" height="785" alt="dnf-group-remove" src="https://github.com/user-attachments/assets/94a9faed-fa2c-4d72-95c0-f54fae1fc961" />

## Check which packages can be upgrade

The command to both refresh the cache, check, and list which packages can be upgraded is **sudo dnf check-update**

<img width="1750" height="446" alt="dnf-check-update01" src="https://github.com/user-attachments/assets/e74ea897-f025-4e49-bfcf-71b246d2ca57" />

<img width="1750" height="446" alt="dnf-check-update02" src="https://github.com/user-attachments/assets/04c9a549-0967-4f28-8bfd-4b6cc518efa5" />

## Upgrading a package

To upgrade a package, execute the command **sudo dnf upgrade package-name**

<img width="1613" height="546" alt="image" src="https://github.com/user-attachments/assets/6b1a9228-4c18-45c8-89bf-c21b205c7daa" />

## Upgrading all packages

The command dnf **update** has been deprecated and has been replaced with dnf **upgrade**

The command to upgrade all packages is **sudo dnf upgrade**

Before running this command the command **sudo dnf check-update** can be executed to have an idea of the upgrades available.

<img width="1742" height="463" alt="dnf-upgrade01" src="https://github.com/user-attachments/assets/aa069a79-f033-4556-b0de-f70fe26778e3" />

<img width="1750" height="443" alt="dnf-upgrade02" src="https://github.com/user-attachments/assets/3e27f974-773b-4039-b99f-ab06015215eb" />
