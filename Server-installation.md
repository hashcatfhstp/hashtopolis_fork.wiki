[Here](https://www.youtube.com/watch?v=O08gddjVbfc&feature=youtu.be) you can find an installation video - **note** the _git-link in the video is not the FHSTP fork_! (Thanks to winxp5421)


**Clone** the **fork-source code** and put it into the `/var/www` dir:   



    cd /var/www
    git clone https://github.com/hashcatfhstp/hashtopolis_fork.git
    sudo chown -R www-data:www-data /var/www/hashtopolis/src

**Change** the **DocumentRoot** in the `/etc/apache2/sites-available/000-default.conf` from **/var/www/html** to **/var/www/hashtopolis**

Make sure that on Apache2 the "AllowOverride" directive is set to allow usage of .htaccess files. This way all the directories which should be protected from HTTP access will be automatically safe.  
Append this to the end of the config:  

    <Directory /var/www/hashtopolis/src>  
        AllowOverride All  
    </Directory>

You may want to increase these PHP parameters to accommodate your intended usage.   

    sudo nano /etc/php/7.x/apache2/php.ini  
    memory_limit = ... eg. 512M  
    upload_max_filesize = ...  eg. 512M
    post_max_size = ...  eg. 512M

In order to leverage the usage of TCP sessions in the python client, the timeout of the server needs to be set to something higher than your status update time (5s by default) (in Apache2 the timeout is 5s by default). For Apache2 you need to add/modify following setting:

    KeepAliveTimeout 10  


secure the mysql installation (set strong PW, remove Users & test dbs etc.):   
    `mysql_secure_installation`

**Create** a **mySQL user** and a **database** to which the **user gets read and write permissions**, under the following URL:   
    `http://<serverIP>/phpmyadmin`

Restart the Apache2 service to apply all changes.  

After the above is complete navigate to your Hashtopolis URL with your favorite browser and you should automatically be forwarded to the installation procedure.  

**Self-signed certificate enabling the use of HTTPS for client communication**   

The following [link](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-18-04) describes how to create a self-signed certificate and use it with an apache webserver.



NOTE: No future updates of this fork should be expected.    