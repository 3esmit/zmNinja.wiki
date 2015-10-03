**Step 1:** Install ZoneMinder
```
sudo  add-apt-repository ppa:iconnor/zoneminder-master
sudo apt-get update
sudo apt-get install zoneminder
```
(just press OK for the prompts you get)

**Step 2:** Set up DB
(change ``abc123`` to the root password for mysql you chose)
```
sudo mysql -uroot -pabc123 < /usr/share/zoneminder/db/zm_create.sql
mysql -uroot -pabc123 -e "grant select,insert,update,delete on zm.* to 'zmuser'@localhost identified by 'zmpass';"
```

**Step 3:** Set up Apache 
```
sudo a2enconf zoneminder
sudo a2enmod rewrite
sudo a2enmod cgi
```
**Step 4:**:Some tweaks that will be needed:

Edit /etc/init.d/zoneminder:

add a ``sleep 10`` right after line 25 that reads ``echo -n "Starting $prog:"``
(The reason we need this sleep is to make sure ZM starts after mysqld starts)

As of Oct 3 2015, zm.conf is not readable by ZM. This is likely a bug and will go away in the next package
```
sudo chown www-data:www-data /etc/zm/zm.conf

```

restart:
```
sudo service apache2 restart
/etc/init.d/zoneminder restart
```