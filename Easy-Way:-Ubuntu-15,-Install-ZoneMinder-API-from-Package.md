**Step 1**: Make sure we add the correct packages
```
sudo  add-apt-repository ppa:iconnor/zoneminder-master
sudo apt-get update
sudo apt-get install mysql-server (if you don't have mysql already installed)
```
The rest of the tutorial will assume you put **abc123** for mysql root user when asked (you are asked for the mysql root password when installing mysql server).

**Step 2**: Install ZoneMinder
```
sudo apt-get install zoneminder
```

**Step 3**: Configure the Database
```
sudo mysql -uroot -pabc123 < /usr/share/zoneminder/db/zm_create.sql
mysql -uroot -pabc123 -e "grant select,insert,update,delete on zm.* to 'zmuser'@localhost identified by 'zmpass';"
```
You don't really need this, but no harm (needed if you are upgrading)
```
sudo /usr/bin/zmupdate.pl
```

**Step 4**: Configure systemd to recognize ZoneMinder and configure Apache correctly:

```
sudo systemctl enable zoneminder
sudo a2enconf zoneminder
sudo a2enmod cgi
sudo a2enmod rewrite
sudo chown -R www-data:www-data /usr/share/zoneminder/
```

This is probably a bug with iconnor's PPA as of Oct 3. After installing, ``zm.conf`` does not have the right read permissions:
```
sudo chown www-data:www-data /etc/zm/zm.conf 
```

** Step 5 **: Restart services
```
sudo service apache2 reload
sudo systemctl restart zoneminder
```