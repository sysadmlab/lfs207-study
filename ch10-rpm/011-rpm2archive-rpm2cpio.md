# rpm2archive and rpm2cpio  

The **rpm2archive** and the **rpm2cpio** utilities are used to extract the files out of **.rpm** packages without installing those packages.

Extracting the contents of a package would help a SysAdmin in a few ways:

1. Compare different versions to find what has changed
2. Replace a deleted or a broken file and restore function
3. Extract rpm packages in non-rpm systems
4. Inspect a third-party package before installing it


## rpm2archive

When a **.rpm** file is given as input to this utility, it creates a **compressed tar** file as output. For example, the command **rpm2archive package.rpm** will output
the file **package.rpm.tgz**, shown below:

<img width="758" height="185" alt="rpm2archive-demo01" src="https://github.com/user-attachments/assets/ff4a8037-934d-488b-8c9f-cd815836629e" />

I can input an **.rpm** file and pipe the output to the **tar** command; the output on the screen is because I used the **-v** option.

For example, the command **rpm2archive - <package.rpm | tar -xzv**  takes the file **package.rpm** as input. 

The utility then passes the output which is **piped** to the **tar** command. No intermediary **.tgz** file is created on disk.

With the specified options **-x** **-z** and **-v** the **tar** command:

1. Opens the compressed file
2. Creates relevant directories under the current working directory and extracts the contents to those directories
3. Displays the verbose list of files on the screen

<img width="1049" height="982" alt="rpm2archive-demo02" src="https://github.com/user-attachments/assets/944e5283-e92e-4cab-b27c-14eb2f99cf99" />

### Note:
While this command **rpm2archive package.rpm** will produce **package.rpm.tgz** as output, **rpm2archive - <package.rpm** will result in an error. That is because
the archive **cannot be output to the terminal**

<img width="753" height="114" alt="rpm2archive-demo03" src="https://github.com/user-attachments/assets/dae4a356-ae35-4388-aec3-972fe90ff80d" />

Hence, I have modified the command just a little bit to produce an output:

<img width="1076" height="328" alt="rpm2archive-demo04" src="https://github.com/user-attachments/assets/466fe2d3-23a2-4d45-8dce-931f6ff55905" />

As shown in the image above, with the command **rpm2archive - <zsh-5.9-15.el10.x86_64.rpm >zsh-5.9-15.el10.x86_64.rpm.tgz**, I have redirected the output to a file. 


## rpm2cpio

The **rpm2cpio** command, unlike the **rpm2archive** command, does **NOT** give an archive file as output when an **.rpm** is mentioned as an argument.

The command **rpm2cpio package.rpm** will **NOT** automatically result in **package.rpm.cpio**. Instead the output must be redirected by specifying a filename.

Executing the command **rpm2cpio package.rpm** will result in "**Error: refusing to output cpio data to terminal**".

<img width="783" height="171" alt="rpm2cpio-demo01" src="https://github.com/user-attachments/assets/a3ab6d38-f0a8-4d77-9cb2-9f600d39355b" />

So the correct command is **rpm2cpio package.rpm > package.cpio**, as shown in the image below:

<img width="767" height="250" alt="rpm2cpio-demo02" src="https://github.com/user-attachments/assets/0e8ceff2-9ac6-4255-8fb1-d63fe59cd155" />

<br>

By executing the command **cpio -t < zsh.cpio**, I can list the files in the **cpio** archive - without extracting the contents to a directory.

<img width="848" height="372" alt="rpm2cpio-demo03" src="https://github.com/user-attachments/assets/f2074b3e-b096-4660-bbf0-153aadec2f85" />

To extract the contents of the **.cpio** file, I executed the command **cpio -ivd < zsh.cpio**. Option **-i** for extract, **-d** for creating the directories, and **-v** for verbose.

<img width="718" height="160" alt="rpm2cpio-demo04" src="https://github.com/user-attachments/assets/339d9e1b-133a-4fd1-af3c-b9fae849b85c" />

Without the option **-d** the command would fail with errors. See image below:

<img width="885" height="419" alt="rpm2cpio-demo05" src="https://github.com/user-attachments/assets/1918d5a8-a849-4668-b63a-5aa0bc7c6eaf" />

### One-step method:
Instead of creating a **.cpio** file from an **.rpm** package and then extracting the **.cpio** file for the contents of the package, I can execute the command
**rpm2cpio package.rpm | cpio -ivd** 
The above command will **pipe** the output of the first command to the **cpio** command without creating an intermediary file on disk. What I end up with are
the extracted contents of the **.rpm** file.

<img width="796" height="293" alt="rpm2cpio-demo06" src="https://github.com/user-attachments/assets/ae52dbd1-771f-43a6-ac5e-f5a5b890c333" />

In the above image, I have intentionally omitted the option **-v** for a crisp output.
