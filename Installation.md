**To install NamelessMC, make sure you have these things:**

* A web server running PHP 5.3+, with PDO, MySQLnd, mcrypt, GD and cURL modules installed
* A MySQL database 

If you wish to use NamelessMC to it's full extent, you can also install these optional things:

**Infractions plugins:**
* [BungeeAdminTools](http://www.spigotmc.org/resources/bungee-admin-tools.444/)
* [Ban Management](http://dev.bukkit.org/bukkit-plugins/ban-management/)
* [MaxBans](http://dev.bukkit.org/bukkit-plugins/maxbans/)
* [LiteBans](https://www.spigotmc.org/resources/litebans.3715/)
* [BungeeUtilisals](https://www.spigotmc.org/resources/bungeeutilisals.7865/)
* [AdvancedBan](https://www.spigotmc.org/resources/advancedban.8695/)

**Donation stores:**
* [Tebex](https://www.tebex.io/)
* [CraftingStore](https://www.craftingstore.net/)

# Installation Guide:

1. *With Nameless Installer:* Download `easy-install.php` from [here](https://github.com/NamelessMC/Nameless-Installer/releases). Upload it to your server. Follow the easy steps to skip needing to upload and setting permissions for all of the files!
   - Once the extraction is complete, you will be forwarded to the installer.

1. *Without Nameless Installer:* Download NamelessMC from [here](https://github.com/NamelessMC/Nameless/releases) and upload it to your web server. Please note, this must be installed in the root as this is a standalone package. (make sure the web server has write access by changing file ownership to `apache:apache`, `www-data:www-data`, or `www:www` depending on your operating system and web server software)
   - Load the index page in your web browser, you will be redirected to the installer.

2. Simply follow the installation.

3. Done! Enjoy using NamelessMC.

# Video tutorial

English: https://www.youtube.com/watch?v=aTcZ8MbBixs (v1.0.15 only)
Spanish: https://www.youtube.com/watch?v=UlJTeYFHzA8 (v2-pre7)

# Common Problems:

### Error 1
**Error:**
`The requested URL was not found on this server`

**Meaning:**

Your Apache webserver is not configured to allow `.htaccess` files

**Fix:**

Varies depending on the server configuration, however [here](http://askubuntu.com/a/48363) is a guide for Ubuntu.

### Error 2
**Error:**
`SQLSTATE[HY000] [2002] No such file or directory`

**Meaning:**

Your web server can't use the `/tmp/mysql.sock` file, as it doesn't exist or has no permissions.

**Fix:**

`ln -s /var/lib/mysql/mysql.sock /tmp/mysql.sock`
If that doesn't work, try giving your web server access to that file.

### Error 3
**Error:**
`No connection could be made because the target machine actively refused it.`

**Meaning:**

Your MySQL information is incorrect, the MySQL database is on a different server and the IP is blocked by MySQL. then there are also the possibility that the firewall is blocking it. Finally it's listening on a different IP.

**Fix:**

Look at your MySQL information and fix the information if there is an information error. Else try to query this in

`GRANT ALL ON *.* to user@localhost IDENTIFIED BY 'password';`

Where you can change the user@ip and password

Else change

`localhost`

To

`127.0.0.1`
