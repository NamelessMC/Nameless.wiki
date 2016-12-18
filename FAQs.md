# FAQs

Here you can find a list of frequently asked questions and their answers.


***


### I'm getting a 404 Not Found error whilst trying to install NamelessMC

One possibility is that you've installed NamelessMC within a subdirectory. A requirement for the package to function is that the files are installed directly into your root directory, or you use a subdomain to point to the subdirectory.

If this is not the case, you will need to modify your server configuration to enable the use of .htaccess files and also Apache's mod_rewrite module.

Usually this occurs if you are running Ubuntu, in which case following all steps within [this guide](http://askubuntu.com/a/48363) should help you out. If it still doesn't work after following the guide, try changing the line **AllowOverride FileInfo** (as in the guide) to **AllowOverride All**, and restart Apache.

Finally, ensure a file named ".htaccess" exists in your web server's root directory containing [these rules](https://raw.githubusercontent.com/NamelessMC/Nameless/master/.htaccess).


***

### Where can I download the NamelessMC plugin?

The NamelessMC plugin is still a work in progress, and unfortunately there's no estimated completion date as of yet. Once it's ready, there will certainly be an announcement in our [Spigot thread](https://www.spigotmc.org/threads/nameless-minecraft-website-software.34810/).

You can find development builds (which will work from Minecraft version 1.8 through to the latest release) on our [Jenkins](http://ci.namelessmc.com), although these are experimental and may contain bugs, and the source code is available in our [plugin repository](https://github.com/NamelessMC/Nameless-Plugin). The plugin will run on Spigot, Bukkit, BungeeCord and Sponge.

If you'd rather not use an experimental development build, there is an unofficial registration plugin available on [Spigot](https://www.spigotmc.org/resources/23337/).

***

### Nameless won't send emails to users

Nameless will try to use PHP's mail function by default, however if this doesn't work there are a few alternatives available.

The first is to install sendmail (for example, **sudo apt-get install sendmail** and then **sudo sendmailconfig** on Ubuntu), and then configure PHP to use this (see the "Configuring PHP mail() function" section of [this page](http://developernote.com/2012/07/how-i-configured-sendmail-for-php-on-ubuntu-server-12-04/), Ubuntu). 

The second is to configure Nameless to use either an SMTP server or Gmail. If you want to use SMTP, try the steps in [this post](https://www.spigotmc.org/threads/nameless-minecraft-website-software.34810/page-67#post-1017639), and if you want to use Gmail try [these steps](https://www.spigotmc.org/threads/nameless-minecraft-website-software.34810/page-70#post-1036444) instead. After completing either of these, you need to head into the AdminCP -> Core -> Email and disable the "Use PHP mail() function?".

Finally, you can disable email verification altogether by disabling "Enable email account verification?" in the AdminCP -> Core -> Email tab, although this isn't recommended as it could effectively mean users can register with any email address.

***

### I'm getting a white screen after installing NamelessMC

This is usually caused by the **cache** folder within the web root (and its subdirectories) not being writable. You will need to modify the permissions recursively of the folder so the process running PHP can write to it.

An _example_ command for Apache on Ubuntu is

`sudo chown -R www-data:www-data /var/www/html/cache`