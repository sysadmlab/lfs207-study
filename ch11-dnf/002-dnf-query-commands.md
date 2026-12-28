# DNF Search Command

## Lessons Learnt while learning "dnf search" command

While learning about the **search** query, I learnt an important aspect of **dnf**.

First, I executed the command **sudo dnf clean all** and I expected that the **cache** file at **/var/cache/dnf** will be cleared. As expected the **cache** was cleared.

Then, I executed the command **dnf search zsh**, expecting **dnf** to connect with the repositories, download the package lists to cache, and respond to the search query.

However, **dnf** did not connect to repositories for the search query, but responded from local cache. This situation caught me by surprise.

Researching further on this, it was only then I learnt that in **Rocky Linux 9.x** and **Rocky Linux 10.x**, systems that are based on **DNF4**, **dnf** has a separate cache for 
privileged users and a separate one for standard users.

The command **sudo dnf clean all** cleaned the **root's** cache, but the query that I ran **dnf search zsh** searched the standard user's cache.

Therefore, each standard user has a **dnf** cache which can be cleared by the user with the command **dnf clean all**

Cache Directory - **root** user's cache is located at **/var/cache/dnf**

Cache Directory - **normal** user's cache is located at **/var/tmp/dnf-username-alphanumerals** (as shown below)

<img width="772" height="447" alt="standard-user-dnf-cache" src="https://github.com/user-attachments/assets/56fdb8fa-99e6-4600-a8fa-518ee70fc71e" />

However, the above locations do **NOT** apply to the latest **DNF5**. Cache locations are different in **DNF5**. See the note towards the end of this page.

### Image 01 - Cleared dnf cache as root user (using sudo)

As seen in the image below, the command **sudo dnf clean all** cleared the cache from **/var/cache/dnf**

<img width="756" height="250" alt="root-cache-cleared" src="https://github.com/user-attachments/assets/0d3527d1-8729-4d6d-8e97-0a388de351d9" />

### Image 02 - Search query as standard user

<img width="940" height="118" alt="query-response-local-cache" src="https://github.com/user-attachments/assets/bb421b28-c37f-4c33-8d16-3412e8192438" />

This is the exact scenario from which I learnt that separate caches exist in systems that use **dnf**.

**NOTE**: Such is **NOT** the case with **apt**. There's just one system-wide cache in **apt** systems.

I cleared the cache with **sudo dnf clean all** which cleared the **root** user's cache. However, I searched for **zsh** as standard user for which the response came 
from the **standard** user's cache.

**NOTE**: Standard users can clear their entire dnf cache with the **dnf clean all** command - without the **sudo**.

### Image 03 - Search query as a root user

<img width="1607" height="543" alt="query-response-download-package-list" src="https://github.com/user-attachments/assets/b0ef8711-8e2a-4d01-8ead-3b98f870ef26" />

As shown in the image above, when I executed the search query as privileged user **sudo dnf search zsh**, **dnf** finds that the local cache which contains the package lists
is empty. Hence, reads the configuration files to connect with online repositories to download package lists, then searches those lists to find the **zsh** package, providing a response.

### NOTE

The location of the cache directories are from **Rocky Linux 9.x** and **Rocky Linux 10.x** - both using **DNF4**.

On my host computer, which is a **Fedora Linux 45 (Workstation Edition)** when **DNF5** is run with **elevated privileges** then **/var/cache/libdnf5** directory is used.

When standard user runs **DNF5** then the directory **~/.cache/libdnf5** is used. Images below:

<img width="1123" height="752" alt="dnf5-as-root" src="https://github.com/user-attachments/assets/be384fc0-d7bb-4925-95fd-d6049c5ac938" />

<img width="1213" height="654" alt="dnf5-as-standard-user" src="https://github.com/user-attachments/assets/37b19484-b79c-48a4-a17e-097424989a90" />

<img width="838" height="375" alt="contents-libdnf5-directory" src="https://github.com/user-attachments/assets/c10ab4b0-b9d7-40ad-96f1-37687ee227a1" />
