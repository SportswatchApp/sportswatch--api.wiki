# Add new domains to SSL certificate
Should have installed dependencies, but in case not: `$ sudo apt install certbot python3-certbot-apache`

Add new domains to `/etc/apache2/sites-available/new-ssl.conf`

`$ sudo certbot --apache` follow the guide and add new domains


