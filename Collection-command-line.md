http://httpd.apache.org/docs/2.4/upgrading.html#access
see upgrade from 2.2 to 2.4

when update apache or anything else
keep tracking upgrade log from source

when upgrade success , all config ( *.ini) will be change to new files
so we need reconfig all * ini files

https://gist.github.com/plasticut/7970006
installing redis

all vhost need add this line 

Require all granted 
(for apache2 2.4 need this field for allow access from user )

install redis server with command line

- git clone https://github.com/nicolasff/phpredis
after clone successed , go to phpredis DIR 
and type commands

 phpize
 ./configuration
 make
 make test
 make install

note: make test is for sure everything working right
