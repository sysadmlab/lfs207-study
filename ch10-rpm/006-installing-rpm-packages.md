# Installing packages with rpm
The command to install packages with **rpm** is **rpm -ivh package-name**. Option **-i** for install, **-v** for verbose, and **-h** to display the progress with hash (#) symbol.

Using **wget** I have downloaded the **binutils** rpm package for installation.

Before installation, I want to query the package I downloaded, so I used the command **rpm -qip binutils-package-file.rpm**

<img width="1123" height="674" alt="binutils-package-info" src="https://github.com/user-attachments/assets/a2b958d1-8398-4958-9cc6-4dc23bcaf400" />

Then I executed the command **rpm -qpR binutils-package-file.rpm** to check what are the capabilities required for the installation of **binutils**.

<img width="904" height="753" alt="capabilities-required" src="https://github.com/user-attachments/assets/158ce775-f1b4-4023-95ac-6ef02647bc9f" />

### Note:

I issued the command **sudo rpm -ivh binutils-package-file.rpm** and the installation did not happen as I expected, because **binutils** was already present.

However, this was a learning - "What happens when I install a package that is already present". Image below:

<img width="1615" height="984" alt="binutils-installation-conflict" src="https://github.com/user-attachments/assets/90ed5378-fca4-4f8d-8a0c-cae38ef66221" />

So now, I'm going to download another package for the installation.

<img width="899" height="611" alt="zsh-package-info" src="https://github.com/user-attachments/assets/e9840dad-2cbb-4a3f-8125-9716a3fd4274" />

<img width="900" height="788" alt="zsh-requires-capabilities" src="https://github.com/user-attachments/assets/6446995b-2976-44c6-8ac4-feb7e42f52ad" />

## Installing zsh and confirming installation

<img width="948" height="727" alt="installing-zsh-rpm-package" src="https://github.com/user-attachments/assets/2860b226-5352-463d-94ce-3e7188ee090a" />

As seen in the image above, the installation went through the **verifying**, **preparing**, and the **installing** stages. 

### Note

I found that I can use the option **-v** for verbose not only with the **-i** install mode, but also with the **-V** verify mode. I'm recording this in the appropriate page.
