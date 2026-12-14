# Uninstalling rpm packages

The option **-e** is used to uninstall (erase) rpm packages.

The command **sudo rpm -e zsh** will uninstall the **zsh** package from the system.

If the uninstall process was successful, **no output is shown** on screen. However, if the package to be uninstalled is required by other packages
in the system, then the uninstall process fails and output is shown on screen.

I can use the option **--test** to perform a dry run of the uninstall and check for failure.

As an example, I tried to perform a dry run of uninstalling the **bash** package and it led to an error - see image below:

<img width="845" height="282" alt="bash-uninstall-failed-dependencies" src="https://github.com/user-attachments/assets/50d6fa1b-1417-410d-ab38-2eb8faa17ecb" />

The option **-v** for verbose can be combined with the option **-e** to see an output for a successful uninstall.

<img width="700" height="238" alt="uninstall-verbose-option" src="https://github.com/user-attachments/assets/ca1365b4-d23f-4fee-821a-67cebde12c66" />
