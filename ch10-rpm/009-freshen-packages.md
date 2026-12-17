# Freshen rpm packages

**Freshening** a package is the process of upgrading a package. This raises a question - if **freshen** can upgrade a package, then what is 
the use of the **upgrade** that I learnt in the previous lesson.

## Freshen versus Upgrade

The command **sudo rpm -Fvh package-name** will upgrade the package **ON CERTAIN CONDITIONS**

1. The package I'm trying to **freshen** must already be installed in the system.
2. If the package I'm trying to **freshen** is **NOT INSTALLED** already, then no action is taken.
3. If the package I'm trying to **freshen** is already up-to-date, then no action is taken.

### Case 1: 
In the image below, I have installed **binutils** package already. The existing package is release 63 and the latest package is release 66 - both belonging to version 2.41.

<img width="882" height="329" alt="freshen-an-existing-package" src="https://github.com/user-attachments/assets/c93a0dcf-0c0c-4acf-ab13-e3c3de2e50f8" />

In this case, the package **binutils** is already installed. So, the **freshen** command will upgrade the package to 2.41-66. The option **-F** for **freshen**, **-v** for verbose,
and **-h** for the hash-symbol progress bar.

### Case 2:
In the image below, I do **NOT** have the package **zsh** installed. Because of this condition, the command **sudo rpm -Fvh** does **NOT** take any action.

<img width="838" height="196" alt="freshen-ignores-not-installed-package" src="https://github.com/user-attachments/assets/026422d4-7ed5-401e-8b27-ea79926e3fac" />

### Case 3:
In the image below, I am doing to upgrade the **zsh** package using the **-U** option. The **zsh** package is not installed already.

<img width="823" height="268" alt="upgrade-a-not-installed-package" src="https://github.com/user-attachments/assets/d6e9bea5-f0d4-436f-b305-07609f8850d7" />

The **upgrade** command **sudo rpm -Uvh package-name** finds that the package is not installed, and installs the package.

The above action is different from the **freshen** task, because **freshen** does **NOT** install packages like **upgrade**.
