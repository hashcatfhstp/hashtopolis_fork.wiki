To set up a Hashtopolis server you will need following components:

* A web server (Apache 2 recommended, but Nginx also possible, read below for nginx notes)
* 64-bit PHP 7.0+
* php-gd modules, pear, php-curl
* MySQL server 5.x with a database user with all privileges on a database
You may want to increase these PHP parameters to accommodate your intended usage.

    sudo nano /etc/php/7.0/apache2/php.ini  
    memory_limit = ...  
    upload_max_filesize = ...  
    post_max_size = ...  

In order to leverage the usage of TCP sessions in the python client, the timeout of the server needs to be set to something higher than your status update time (5s by default) (in Apache2 the timeout is 5s by default). For Apache2 you need to add/modify following setting:

    KeepAliveTimeout 10