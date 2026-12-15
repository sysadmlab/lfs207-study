# Updating rpm packages

The option to **update** packages is **-U** and this can be combined with the **-v** for verbose and **-h** for hash symbol progress bar.

The Rocky Linux VM has curl installed and using the command **rpm -qi curl** the installed package is **curl-8.12.1-4.el10_2.6.x86_64**

<img width="959" height="540" alt="installed-version-curl" src="https://github.com/user-attachments/assets/5e553233-9eb6-4d7f-9869-8bcd49f7ae67" />

For the purposes of this demo, I have downloaded the latest release of the **Curl** package: **curl-8.12.1-9.el10_3.x86_64.rpm** and will update the existing version to the latest.

During the update process the old version is removed only after the new version has been installed.

Configuration files from the existing version are saved with the **.rpmsave** extension.

Instead of **updating**, if I install a package and an older version of the package has been installed already, then this situation leads to conflicts and the process fails.

<img width="1626" height="379" alt="install-instead-of-update-error" src="https://github.com/user-attachments/assets/99dc2d4b-b696-4164-a1c3-92fb7b061bb2" />

In the image above, an older instance of the package **openssl-libs** was already present in the system. Instead of using the option **-U** for update, I used the option **-i** for install. That's
why the process failed, showing conflicts.

I have NOT updated the **curl** package because the dependency (**libcurl**) must be updated first. I downloaded **libcurl** and tried to update, but **libcurl**, in turn, depends on
two more packages that need to be updated.

<img width="893" height="359" alt="update-dependency-failures" src="https://github.com/user-attachments/assets/4f5d78b5-af84-4ae8-aefa-576b5ad56bc3" />

Because of this cyclic process, I have not update **curl**.
