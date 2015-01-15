Welcome to the apache-config1 wiki!

# /etc/httpd/extra/httpd-vhosts.conf

`<Directory / >
Options FollowSymLinks
AllowOverride None
</Directory>
<Directory /www/testSite>
Options Indexes FollowSymLinks MultiViews
AllowOverride All
Require all granted
</Directory>`
