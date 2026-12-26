# DNF Basics

## What is DNF ?
DNF is to RPM what APT is to DPKG.

RPM is the lower-level utility that installs a package that is locally available in the system. Installation does NOT proceed if all dependencies are NOT met.
RPM does NOT resolve dependency issues. RPM is NOT aware of repositories and does NOT download anything to complete the installation.

DNF is the higher-level utility that works on top of RPM to fill the gaps mentioned above. DNF works out the dependencies, checks repositories, and downloads
packages from repositories, verifies integrity, and calls on RPM to perform the installation.


## Configuration Files for Repositories

The configuration files for repositories that DNF looks for are located at **/etc/yum.repos.d/** and have the extension **.repo**.

As shown below, in both my Rocky Linux VMs, there are 5 configuration files ending with the **.repo** filename extension.

<img width="659" height="394" alt="repo-config-files" src="https://github.com/user-attachments/assets/a59450e9-438a-49a5-9d49-262e1ca71338" />

I opened the files **rocky.repo** and **rocky-security.repo** and the contents are of the format shown in the image below:

<img width="1035" height="809" alt="repo-config-file-format" src="https://github.com/user-attachments/assets/5f5a0078-6077-44e4-bec7-80b0cd728770" />

The above image shows **repository sections** (repo-sections). A configuration file may contains many such sections.

Each repo-section has a **section header** which contains the **repository ID**. **baseos** and **security** which are written within square brackets[] are repository IDs.

Below the repository ID is the **name=Rocky Linux $releasever - BaseOS** which is a "human-readable description". The repository section has settings such as **mirrorlist** which is
a list of URLs for DNF to use, then a **baseurl** which is a direct URL for the repository that is currently "commented out", whether to verify package signatures, enable or disable repo,
how long the cached metadata is valid, and so on.

## DNF Cache

DNF stores its cache at **/var/cache/dnf**. The components of this cache can be cleaned using the command **sudo dnf clean**.

<img width="739" height="94" alt="clean-dnf-cache" src="https://github.com/user-attachments/assets/bbe3932e-d3d0-4107-91a5-e909b1c1e4ac" />

The image below is state of the **cache** directory after I executed the command **sudo dnf clean all**.

<img width="789" height="226" alt="dnf-clean-all" src="https://github.com/user-attachments/assets/c53741b5-8d65-43d7-9b30-31cc0951dc3c" />

Then, I executed the command **sudo dnf upgrade** which rebuilt the cache - as seen in the image below:

<img width="804" height="327" alt="dnf-cache-rebuilt" src="https://github.com/user-attachments/assets/6bf88371-900c-43e6-bd72-f1212ca2241a" />
