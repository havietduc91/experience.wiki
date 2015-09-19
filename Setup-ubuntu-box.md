# Ubuntu apt : Package manager for ubuntu
1. apt-get install PACKAGENAME
2. apt-cache search PACKAGENAME
3. apt-get remove PACKAGENAME


# 0. As root
  As root, mean you are at root user . To do this. Type
  `sudo su -`

# 1. install OS software

    git,
    apache2,
    php5,
    php5-dev,
    mongodb-server,
    redis-server,
    php5-pear (php-pear),
    apache2-lib-modphp,
    php5-gd,

    As root,
    apt-get install git
    apt-get install apache2
    apt-get install libapache2-mod-php5

    apt-get install php5
    apt-get install php5-dev
    apt-get install php-pear
    apt-get install php5-mongo
    apt-get install php5-json
    apt-get install mongodb-server
    apt-get install redis-server

# 2. Config apache
As root, enable mods with commands

    cd /etc/apache2/mods-available
    a2enmod rewrite
    a2enmod headers


## with apache 2.4
add this line `Require all granted` into all vhost files , at `/etc/apache2/sites-available`
 - insert into <Document></Document>

# 3. Config PHP
Open `/etc/php5/conf.d/php.ini` or /etc/php5/php.ini then find short_open_tag and edit this line into php.ini
    
    `short_open_tag=On` 

This will you use short PHP `<?` opening tag

# 4. Config vhost fun.local
add `fun.local` (copy from `/fun/misc/fun.local` to `/etc/apache2/sites-available`)

    `a2ensite fun.local`

add "127.0.0.1 fun.local" to /etc/hosts -> 

    `sudo service network-manager restart` 

Hoặc đơn giản là /etc/init.d/networking restart nếu dòng trên ko work (tùy version của ubuntu)

then restart apache-service

    `sudo service apache2 restart`

# 5. Install php modules/extensions/driver

    git clone https://github.com/mongodb/mongo-php-driver
    cd `mongo-php-driver`
    phpize
    ./configure
    make
    sudo make install

# 7. Install redis extension -> 
    git clone https://github.com/nicolasff/phpredis
    cd phpredis
    phpize
    ./configure
    make
    make test
    sudo make install
  

Enable the extensions: Config file sand.ini in `/etc/php5/conf.d`  or in `/etc/php5/apache(2)/conf.d`

    extension=redis.so
    extension=mongo.so
    mongo.auto_reconnect = true
    mongo.allow_persistent = On
    mongo.max_persistent = -1
    mongo.max_connections = -1
    ;mongo.default_host = www.example.com
    mongo.default_port = 42
    mongo.chunk_size = 1024
    mongo.cmd = "$"

# 9 . Sample vhost file
    
    terminal: cd /etc/apache2/sites-available/
    Create file: example.local.conf
    like as:

    <VirtualHost *:80>
    ServerName inventory.local
    DocumentRoot /home/steve/Code/git/fun/public
    <Directory />
         Options            FollowSymLinks
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
    </Directory>
    <Directory "/home/steve/Code/git/fun/public">
         Options            Indexes  FollowSymLinks
         AllowOverride None
         AllowOverride      All
         Order              allow,deny
         Allow              from all
         RewriteEngine On
    </Directory>
    AccessFileName     .htaccess
    SetEnv CODENAME fun
    SetEnv SITE inventory
    SetEnv LAYOUT inventory
    SetENV ROUTES inventory
    SetENV PERMISSIONS inventory
    SetENV DEFINES inventory
    SetENV DATABASE inventory
    SetEnv LANGUAGE en
    </VirtualHost>


      terminal: sudo a2ensite example.local.conf
      Edit file hosts
      terminal: sudo vim /etc/hosts
      add line: 127.0.0.1 example.local
      terminal: sudo service apache2 restart

# Bonus. Setup mongoDB custom version
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
    sudo apt-get update
    sudo apt-get install mongodb-org
    apt-get install mongodb-org=2.6.0 mongodb-org-server=2.6.0 mongodb-org-shell=2.6.0 mongodb-org-mongos=2.6.0 mongodb-org-tools=2.6.0

    sudo service mongod start

