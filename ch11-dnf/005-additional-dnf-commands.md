# Additional DNF Commands

The course material introduces some additional commands in this lesson.

## Listing additional dnf plugins

The command **sudo dnf list dnf-plugins-core** lists the installed and the available plugins package.

<img width="1027" height="157" alt="list-dnf-plugins-core" src="https://github.com/user-attachments/assets/297b9a53-e592-4fc4-bc9a-99f82d834f22" />

### dnf-plugins-core package

This package consists of the sub-commands **config-manager**, **download**, and **needs-restarting**.

The **config-manager** is an important sub-command that is used to manage repository configuration and dnf settings from the command line.

The **download** sub-command is used to download **.rpm** package file (only the mentioned package and no dependencies) by default to the present working directory, 
without installing the package.

The **needs-restarting** sub-command shows **processes**, **services**, or the **whole system** that need a restart after installing updates.

<img width="1180" height="705" alt="info-dnf-plugins-core" src="https://github.com/user-attachments/assets/1bab83a7-da58-4af4-b53b-424618c40f47" />

The command **sudo dnf info dnf-plugins-core** provide more information about the plugins.

## Listing repositories and repository information

The command **sudo dnf repolist** lists the repositories that are enabled. The command **sudo dnf repoinfo** provides more information about each of the enabled repositories.

<img width="1396" height="969" alt="dnf-repolist-repoinfo" src="https://github.com/user-attachments/assets/23342fd0-ba47-46bc-b560-266c613499e4" />

## dnf shell

**sudo dnf shell** - in this version of the command, a prompt opens up in which I can type commands one after the other.

<img width="1276" height="353" alt="dnf-shell" src="https://github.com/user-attachments/assets/da9333dc-8087-4f05-a23d-b067a297ca59" />

### Note: When using "download" in "dnf shell"

The package was downloaded to **/var/cache/dnf/baseos-hash/packages/** See image below:

<img width="742" height="128" alt="different-download-location" src="https://github.com/user-attachments/assets/771440cc-9b83-4137-b1ae-f7eb3b71793a" />

However the command **sudo dnf download bash** downloads the package to the present working directory.

**sudo dnf shell /path/to/file** - in this version of the command I can provide the path to file that contains a set of commands to execute.

<img width="918" height="503" alt="dnf-shell-file" src="https://github.com/user-attachments/assets/52ee171c-ec79-4c3e-bf23-13f1e66553a0" />

## dnf install --downloadonly versus dnf download

<img width="1654" height="691" alt="downloadonly-versus-download" src="https://github.com/user-attachments/assets/4b49c894-5aa7-42b5-af60-843f47a3c2c6" />

The image above is a comparison of the commands **sudo dnf install --downloadonly openssh** and **sudo dnf download openssh**

I have marked the differences with numbers.

**--downloadonly** checks if **openssh** is already installed and displays the version information.

**download** does not take such actions. It simply downloads the package.

**--downloadonly** works out the dependencies.

**download** does not take such actions.

**--downloadonly** notifies that 3 packages can be upgraded - openssh, openssh-server, and openssh-clients. Then I'm notified that DNF will only download these packages. This portion
of the message shows that the components that are related to openssh are also downloaded. This is a sign that the dependencies have been worked out.

**download** - as mentioned earlier does not take these actions. It simply download the package.

**--downloadonly** - the packages are downloaded to **/var/cache/dnf/repo-id-hash/packages/ - as shown below. The packages can be upgraded using the command **sudo dnf upgrade openssh**

<img width="992" height="203" alt="downloaded-to-dnf-cache" src="https://github.com/user-attachments/assets/ed1c82b8-8084-4a5d-9a7a-04a1ef8d4799" />

**download** has downloaded the package to the present working directory. It is for me to find out the dependencies and download those packages manually.

<img width="923" height="99" alt="download-to-pwd" src="https://github.com/user-attachments/assets/ce2464e8-7a41-4283-974d-4d7666cf0e75" />

## dnf history

The command **sudo dnf history** provides the history of every transaction on a system. History only logs transactions that actually install, remove or change packages.

<img width="1635" height="334" alt="dnf-history" src="https://github.com/user-attachments/assets/8e41c673-47c1-41cf-b382-080ce1e5c52b" />

In the image above, the history has an ID: the transaction number, Command line: what was run, Date and Time, Action: a summary of the types of change across 
the whole transaction, and Altered: how many packages changed.
