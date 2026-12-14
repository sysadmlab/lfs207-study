## Update to MEGAsync issue - 14122026-1053

I ran **sudo dnf upgrade --refresh** a while ago and noticed that there were no downgrades or skipped packages.

Checking the messages further, it appears that Megasync has rebuilt their app to support Qt 6.12. The nessage log can be found at - ch10-rpm/dnfupgrade14122026-1033.txt

The Package version has remained the same, but the release has changed.

The following image shows the installed and available Megasync packages:

<img width="791" height="328" alt="megasync-installed-available-pkgs" src="https://github.com/user-attachments/assets/69a789a0-32a4-437f-89ee-0fbfe26fec03" />

The following image shows information such as the **build date** of the rebuilt package:

<img width="1718" height="615" alt="rebuilt-pkg-build-date" src="https://github.com/user-attachments/assets/421cd08b-a9b7-4045-85ed-6eab0012179a" />

### To Conclude, I will continue with the operation and upgrade my system. I believe that there is no need to use the --exclude=megasync parameter.

<br>

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


## Real-world case: MEGAsync blocking a Qt update (Fedora 45, 12 Dec 2026)

### Situation
`sudo dnf upgrade --refresh` stopped with:

    Problem: installed package megasync-7.0.0-2.1.x86_64 requires
    libQt6Gui.so.6(Qt_6.11_PRIVATE_API)(64bit), but none of the providers can be installed

dnf proposed downgrading megasync 7.0.0-2.1 (MEGA repo) to 6.7.0.3-1.fc45
(RPM Fusion nonfree), alongside 124 other upgrades. I didn't approve it and investigated.

### What I did
1. **Inspected the latest MEGAsync RPM from MEGA's repo**
   - `wget https://mega.nz/linux/repo/Fedora_45/x86_64/megasync-Fedora_45.x86_64.rpm`
   - `rpm -qip megasync-Fedora_45.x86_64.rpm` → still 7.0.0-2.1, built 04 Dec 2026, signed by MEGA
   - Finding: MEGA had not yet released a build for the new Qt.
2. **Traced the missing capability**
   - `dnf provides "libQt6Gui.so.6(Qt_6.11_PRIVATE_API)(64bit)"`
   - Only qt6-qtbase-gui 6.11.2 builds provide it (@System, fedora, updates).
   - The update wants qt6-qtbase-gui 6.12.1, which doesn't provide it.
3. **Checked the installed Qt package** with `rpm -qi qt6-qtbase-gui` (6.11.2-4.fc45).
4. **Tried installing the older qt6-qtbase-gui 6.11.2-3.** dnf showed this would be a downgrade, so I aborted.
5. **Held off on all updates** until I understood the problem.

### Root cause
- Fedora 45 updates moved Qt 6.11 → 6.12.
- MEGA's megasync uses (`Qt_6.11_PRIVATE_API`), so the app needs a rebuild for every Qt minor release.

### Lessons
- `rpm -qip <file>` queries a package **file**; `rpm -qi <name>` queries the **installed** package.
- Check a package's dependencies: `rpm -q --requires megasync | grep -i private`
- Downgrading Qt 6.11.2-4 → 6.11.2-3 wouldn't help; both are 6.11.
  The conflict is the move to 6.12.
- Don't let one third-party package block every other update.
  Update the rest with: `sudo dnf upgrade --refresh --exclude=megasync`


  ### Screenshots
  <img width="1920" height="535" alt="Screenshot From 2026-12-12 10-34-07" src="https://github.com/user-attachments/assets/35bf8097-3a51-4e52-8616-379d36143c69" />


  <img width="1920" height="307" alt="Screenshot From 2026-12-12 10-43-35" src="https://github.com/user-attachments/assets/47b64e2b-06c4-4004-9b6a-327dd13a80ae" />


  <img width="1937" height="657" alt="Screenshot From 2026-12-12 10-23-02" src="https://github.com/user-attachments/assets/a93a7f8e-de0a-48d0-b6f5-ee0980def81a" />


  <img width="1047" height="437" alt="Screenshot From 2026-12-12 10-34-29" src="https://github.com/user-attachments/assets/2df7333f-88ad-4ea1-b3ba-e4d8dd260c27" />


  <img width="1043" height="550" alt="Screenshot From 2026-12-12 10-35-34" src="https://github.com/user-attachments/assets/89b5ec7c-9cc9-4f2e-9db6-17e4ff333bbc" />


  <img width="1322" height="800" alt="Screenshot From 2026-12-12 10-38-43" src="https://github.com/user-attachments/assets/4fc0a178-8fea-44c1-855d-97f153afb5d3" />


  





