on file "/etc/httpd/conf/httpd.conf" replace the lines:

1- LoadModule php7_module modules/libphp7.so <br/> 
2- AddHandler php7-script php <br/> 
3- Include conf/extra/php7_module.conf <br/> 

for:

1- LoadModule php_module modules/libphp.so <br/> 
2- AddHandler php-script php <br/> 
3- Include conf/extra/php_module.co <br/> 

restart httpd service: "sudo systemctl restart httpd.service" and check its status: "systemctl status httpd.service"