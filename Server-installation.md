Get the source of this Hashtopolis-Fork:
 

* Clone the full Fork-Repository to the location on the web server where it should run (probably `/var/www`), protect the directories which are outside of `src` and keep the git repository intact.  

Clone the source code and put it into the www dir:   

    git clone https://github.com/hashcatfhstp/hashtopolis_fork.gitt
    sudo cp -r hashtopolis /var/www/hashtopolis
    sudo chown -R www-data:www-data /var/www/hashtopolis
Make sure that on Apache the "AllowOverride" directive is set to allow usage of .htaccess files. This way all the directories which should be protected from HTTP access will be automatically safe.







Please check that you have the proper permissions set on files and folders within Hashtopolis' webroot.  

After the above is complete navigate to your Hashtopolis URL with your favorite browser and you should automatically be forwarded to the installation procedure.  

NOTE: No future updates of this fork should be expected.    