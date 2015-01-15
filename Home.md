Welcome to the apache-config1 wiki!

`<Directory / >
Options FollowSymLinks
AllowOverride None
</Directory>
<Directory /www/testSite>
Options Indexes FollowSymLinks MultiViews
AllowOverride All
Require all granted
</Directory>`
