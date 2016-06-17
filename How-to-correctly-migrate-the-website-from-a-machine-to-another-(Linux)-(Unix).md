**Guide with Apache 2.2.xx**

1. EXECUTE THIS (NEW MACHINE)

* `apt-get install Apache2`
* `apt-get install php5-common libapache2-mod-php5 php5-cli`
* `apt-get install php5-mysql`
* `apt-get install php-mysqlnd`
* `apt-get install php5-mcrypt`
* `service apache2 restart`
* `apt-get install php5-curl`
* `service apache2 restart`


2. EXECUTE THIS (OLD MACHINE)

* `apt-get install zip`
* `zip -r /var/www.zip /var/www`
* `scp -r /var/www.zip yournewip:/var/`


3. EXECUTE THIS (NEW MACHINE)

* `apt-get install unzip`
* `unzip -r /var/www.zip`


4. Make sure that your old website files are now located:

* `/var/www`


5. EXECUTE THIS (OLD MACHINE) (You can skip this step, BUT SEE THE NOTE YOU'LL FIND JUST AFTER THIS STEPS)

* `scp -r /etc/apache2/sites-available yournewip:/etc/apache2/sites-available`


6. EXECUTE THIS (NEW MACHINE)

* `a2enmod rewrite`
* `service apache2 restart`



***



**NOTES:**
**For advanced users and alternative migration options (advanced users only)**

* `1. Apache 2.4: make sure your website info is set to _Directory /var/www/_ not to Directory _/var/www/http_`
* `1.1 cd /etc/apache2/sites-available`
* `1.2 ls`
* `1.3 vi (your default website config file, you'll find it with ls command)`
* `1.4 change the directory path`





* `2. You can also create a new config website file for newer apache versions (in the case you're downgrading or you don't want to replace the new configs)`
* `2.1 cd /etc/apache2/sites-available`
* `2.2 ls`
* `2.3 vi (your default website config file, you'll find it with ls command)`
* `2.4 replace all "AllowOverride None" to "AllowOverride All"`
* `2.5 remove first namelessmc .htcaccess line`
* `2.6 service apache2 restart`



***



You're done! :)