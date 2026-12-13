# Verify rpm packages

The command **rpm -V package-name** can be used to verify whether files belonging to a package are consistent with the rpm database.

When I execute the command **rpm -V net-tools** a series of checks are performed. If the package is consistent then **there is NO output** (as shown below).

<img width="635" height="132" alt="no-output-when-consistent" src="https://github.com/user-attachments/assets/08729ead-cf7e-433c-8dc7-e4c694920207" />

Only when something does NOT add up, does the **rpm -V** command produce an output. For example let's consider the following example:

In the image below, the command **rpm -V logrotate** does NOT produce any output since consistency of the files in the package tally with the database.

<img width="635" height="85" alt="demo-logrotate-01" src="https://github.com/user-attachments/assets/d0bd5479-d153-4d60-a2e5-0f954c63775b" />

Then I opened the file **/etc/logrotate.conf** and added some text to modify the file.

<img width="645" height="264" alt="modified-logrotate-conf" src="https://github.com/user-attachments/assets/00aabad1-8082-48fe-9a82-4a7e05ead363" />

Now when I execute the command **rpm -V logrotate**, I see an output that consists of alphabets, number, and period symbols. As shown below:

<img width="637" height="99" alt="demo-lorotate-02" src="https://github.com/user-attachments/assets/0940cd60-863e-451c-aad4-78272e507ded" />

<br>

## Checks performed by the rpm -V command

The output of **rpm -V** command has a row of nine checks, followed by a label for the file type. 

**rpm** runs nine checks on each file. Every position in row is one check, and the nine checks are always in the same order:

| Position | Letter | Checks the file's...  |
|----------|--------|-----------------------|
| 1        | `S`    | Size                  |
| 2        | `M`    | Mode (permissions)    |
| 3        | `5`    | Contents (checksum)   |
| 4        | `D`    | Device number         |
| 5        | `L`    | Symlink target        |
| 6        | `U`    | User (owner)          |
| 7        | `G`    | Group                 |
| 8        | `T`    | Time (last modified)  |
| 9        | `P`    | Capabilities          |

A period **.** means that the checks for this field has passed. Anything mentioned in the list above signals an inconsistency.

Coming back to the **logrotate** example, the output showed:

| Position | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   |
|----------|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| Result   | `S` | `.` | `5` | `.` | `.` | `.` | `.` | `T` | `.` |

<img width="580" height="90" alt="what-the-checks-mean" src="https://github.com/user-attachments/assets/bd5c0057-ad59-43b5-8502-eaff46068148" />

So after I intentionally edited the **/etc/logrotate.conf** file, Size, Contents, and Time(last modified) are inconsistent when compared with the **rpm** database.

I have no reverted the changed I made to the **/etc/logrotate.conf** file. When I executed the command again, all the checks have passed except for the **Time**(last modified), a result I expected.

<img width="580" height="90" alt="reverting-changes-logrotate" src="https://github.com/user-attachments/assets/4dd91da1-1a55-4be0-98e4-b0a8b3fc063f" />

### Note
In the **Installing rpm packages** lesson, I noticed the use of the option **-v** for verbose. I wanted to check if this option can be combined with the **-V** for verify option.

When I executed the command **rpm -V zsh**, if everything is consistent I do NOT see an output.

So I though what would happen if I executed **rpm -Vv zsh**, and I see the verbose reponse. **rpm** verifies every file in the package and reports it to standard output.

<img width="689" height="318" alt="rpm-V-versus-rpm-Vv" src="https://github.com/user-attachments/assets/5f447ab3-88c0-48b1-bce8-84f395702278" />
