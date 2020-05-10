Get the source of this Hashtopolis-Fork:
 

* Clone the full Fork-Repository to the location on the web server where it should run (probably `/var/www`), protect the directories which are outside of `src` and keep the git repository intact.  

**Clone** the **source code** and put it into the `/var/www` dir:   

    cd /var/www
    git clone https://github.com/hashcatfhstp/hashtopolis_fork.git
    sudo chown -R www-data:www-data /var/www/hashtopolis/src

**Change** the **DocumentRoot** in the `/etc/apache2/sites-available/000-default.conf` from **/var/www/html** to **/var/www/hashtopolis**

Make sure that on Apache2 the "AllowOverride" directive is set to allow usage of .htaccess files. This way all the directories which should be protected from HTTP access will be automatically safe.  
Append this to the end of the config:  

    <Directory /var/www/hashtopolis/src>  
        AllowOverride All  
    </Directory>

Restart the Apache2 service to apply all changes.  

After the above is complete navigate to your Hashtopolis URL with your favorite browser and you should automatically be forwarded to the installation procedure.  

NOTE: No future updates of this fork should be expected.    