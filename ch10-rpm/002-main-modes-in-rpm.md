# rpm modes  
I noticed that there are modes in **rpm**. Each mode has its own option, like **-q** for query mode, that combines with other (sub)-options.  
So I had to make a separate page to list the six main modes. Hence I'm inserting this page. <br>  

| Mode    | Option | Function                                                  |
|---------|--------|-----------------------------------------------------------|
| Query   | `-q`   | Read information                                          |
| Verify  | `-V`   | Compare installed files against the database              |
| Install | `-i`   | Install a new package                                     |
| Erase   | `-e`   | Uninstall a package                                       |
| Upgrade | `-U`   | Upgrade a package, or install if not already installed    |
| Freshen | `-F`   | Upgrade a package only if it's already installed          |    

### Example:  
I have to **query** the **rpm** database to list an installed package. Hence, I'd use the query mode option **-q**. Along with the option **-a**, I can list all installed packages.  
The command **rpm -qa** will list all installed packages.  
