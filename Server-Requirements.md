To set up a Hashtopolis server you will need following components:

* A web server (Apache 2.4.x recommended)
* 64-bit PHP 7.0+
* php-gd modules, pear, php-curl
* MySQL server 5.x with a database user with all privileges on a database   

Installation procedure
Install required software:   

    sudo apt update && sudo apt upgrade
    sudo apt install mysql-server
    sudo apt install apache2
    sudo apt install libapache2-mod-php php-mysql php php-gd php-pear php-curl
    sudo apt install git
    sudo apt install phpmyadmin
   


You may want to increase these PHP parameters to accommodate your intended usage.   

    sudo nano /etc/php/7.x/apache2/php.ini  
    memory_limit = ... eg. 512M  
    upload_max_filesize = ...  eg. 512M
    post_max_size = ...  eg. 512M

In order to leverage the usage of TCP sessions in the python client, the timeout of the server needs to be set to something higher than your status update time (5s by default) (in Apache2 the timeout is 5s by default). For Apache2 you need to add/modify following setting:

    KeepAliveTimeout 10  

## Ubuntu 16.10 Install with Apache2  

[Here](https://www.youtube.com/watch?v=O08gddjVbfc&feature=youtu.be) you can find an installation video - **note** the _git-link in the video is not the FHSTP fork_! (Thanks to winxp5421)



secure the mysql installation (set strong PW, remove Users & test dbs etc.):   
    `mysql_secure_installation`

**Create** a **mySQL user** and a **database** to which the **user gets read and write permissions**, under the following URL:   
    `http://<serverIP>/phpmyadmin`
