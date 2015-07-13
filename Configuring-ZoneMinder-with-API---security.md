#ZoneMinder installation with APIs 

As of `Jun 30, 2015`, there is no package available with APIs. You need to install from source.
The rest of the instructions assume Ubuntu 14.04. You will have to adapt to your distro.

This wiki covers both how to install ZM and then set up the APIs

####Cmake install instructions for Zoneminder 
#####(From Source, Ubuntu 14)

#####Step 1: Make sure you have all dependencies 
(Note that you may already have many of these)


```bash
sudo apt-get update
sudo apt-get install cmake git
sudo aptitude install -y apache2 mysql-server php5 php5-mysql build-essential libmysqlclient-dev libssl-dev libbz2-dev libpcre3-dev libdbi-perl libarchive-zip-perl libdate-manip-perl libdevice-serialport-perl libmime-perl libpcre3 libwww-perl libdbd-mysql-perl libsys-mmap-perl yasm automake autoconf libjpeg8-dev libjpeg8 apache2-mpm-prefork libapache2-mod-php5 php5-cli libphp-serialization-perl libgnutls-dev libjpeg8-dev libavcodec-dev libavformat-dev libswscale-dev libavutil-dev libv4l-dev libtool ffmpeg libnetpbm10-dev libavdevice-dev libmime-lite-perl dh-autoreconf dpatch policykit-1 libpolkit-gobject-1-dev  libextutils-pkgconfig-perl libcurl3 libvlc-dev libcurl4-openssl-dev cakephp curl
```


In the options that come up for mySQL use your own password for mysql. For the rest of the instructions, lets assume your password is “abc123” (you can press enter for other details)


#####Step 2 - Download Zoneminder

```bash
git clone https://github.com/ZoneMinder/ZoneMinder.git
cd ZoneMinder/
git submodule init
git submodule update
```

#####Step 3 - Configure Zoneminder

(replace password with your own. Also, this is ubuntu - where this is the cgi-bin dir)

This will install ZM to **/usr/local/share/zoneminder/**:
```bash
cmake -DZM_DB_USER=root -DZM_DB_PASS=abc123 -DZM_CGIDIR=/usr/local/libexec/zoneminder/cgi-bin .
make
sudo make install
```

```bash
sudo ./zmlinkcontent.sh
mysql -uroot -pabc123 <db/zm_create.sql 
sudo cp scripts/zm /etc/init.d/
```

Edit **/etc/init.d/zm**:

* Comment out the lines that say `status httpd` and `status mysqld` (around line 115 & 116)
* change LOCKFILE to `/var/lock/zm` (around line 15)
* Comment out `. /etc/rc.d/init.d/functions` (around line 10)
* line 53 and 66 - the ones that say `$“Starting $prog”` and `$“Stopping $prog”` - remove the ‘$’ in front
* In `start()` (around line 32) add a `sleep 5` right at the start (around line 32)
* around line 68, in function `stop()` Change `[$RETVAL = 0 ] && success || failure` to
```bash
[ $RETVAL = 0 ] && echo success
[ $RETVAL != 0 ] && echo failure
```
* Do the same thing for function `start()` around line 56

```bash
sudo mkdir -p /etc/zm
sudo cp ~/ZoneMinder/misc/apache.conf /etc/zm
sudo ln -s /etc/zm/apache.conf /etc/apache2/conf-available/zoneminder.conf
sudo a2enconf zoneminder
sudo adduser www-data video
sudo mkdir /var/log/zm
sudo  a2enmod headers
sudo a2enmod cgi
```
```bash
sudo vi /etc/zm/apache.conf
```
replace contents with this:

```bash
Alias /zm /usr/local/share/zoneminder/www
ScriptAlias /cgi-bin /usr/local/libexec/zoneminder/cgi-bin
<Directory /usr/local/share/zoneminder/www/api>
#       AuthType Basic
#       AuthName "Authentication Required"
#       AuthUserFile "/usr/local/share/zoneminder/www/password/auth"
#       Require valid-user
        Order allow,deny
        Allow from all
</Directory>

    <Directory /usr/local/share/zoneminder/www>
        Header set Access-Control-Allow-Origin "*"
        Options Indexes FollowSymLinks
        Allow from all
        Order allow,deny
        AllowOverride All
        <IfModule mod_dir.c>
    DirectoryIndex index.php
  </IfModule>
    </Directory>
```

Add this to **/etc/apache2/apache2.conf**

```
<Directory /usr/local/share>
        AllowOverride None
        Require all granted
</Directory>

<Directory /usr/local/libexec/zoneminder/cgi-bin>
        AllowOverride None
        Require all granted
</Directory>

```

Now edit **/etc/apache2/conf-available/serve-cgi-bin.conf**
If there is a ScriptAlias line, comment it out
(for example ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/)

```bash
sudo service apache2 restart
sudo /etc/init.d/zm start
```

You should now be able to log into ZM at `http://server/zm`

Once logged in, enable OPT_AUTH, log in with admin/admin and set up your monitors

#####Adding APIs

```bash
sudo apt-get install cakephp
sudo a2enmod rewrite
sudo service apache2 restart
sudo chown -R www-data:www-data /usr/local/share/zoneminder/www
```

This should already be done, but if not:
Edit
**/usr/local/share/zoneminder/www/api/.htaccess**
AND **/usr/local/share/zoneminder/www/api/app/.htaccess**
Add the line: `RewriteBase /zm/api` in them

For example, this is what /usr/local/share/zoneminder/www/api/.htaccess would look like 

```bash
<IfModule mod_rewrite.c>
   RewriteEngine on
   RewriteRule ^$ app/webroot/ [L]
   RewriteRule (.*) app/webroot/$1 [L]
RewriteBase /zm/api
</IfModule>
```

```bash
sudo service apache2 restart
```

Next up do the following
```
cd /usr/local/share/zoneminder/www/api/app
rm -fr Plugin/Crud/
curl -sS https://getcomposer.org/installer | php
./composer.phar require friendsofcake/crud:~3.0
```


Try out the API. 

```bash
curl http://localhost/zm/api/host/getVersion.json 
```

If this does not work, you will have to review what you missed above
You should get something like 
```bash
{
    "version": "1.28.1",
    "apiversion": "1.28.1.1"
}
```

#####Adding Security to APIs

This just adds a basic layer of security till ZM devs integrate
API auth into ZM auth

In this example, we will configure a user called ‘apiuser’ and store
credentials in  **/usr/local/share/zoneminder/www/password**
Feel free to use any other name and location

```bash
sudo apt-get install apache2-utils
mkdir -p /usr/local/share/zoneminder/www/password
htpasswd -c /usr/local/share/zoneminder/www/password/auth apiuser
```

This will ask you for a password, go ahead and type in your password

This will then create **/usr/local/share/zoneminder/www/password** with your password hash
Now go ahead and edit **/etc/zm/apache.conf** and make sure these lines are **UNCOMMENTED**

```bash
    AuthType Basic
    AuthName "Authentication Required"
    AuthUserFile "/usr/local/share/zoneminder/www/password/auth"
    Require valid-user
```

```bash
sudo service apache2 restart
```

Now try curl `http://localhost/zm/api/host/getVersion.json`

This should now **fail** with an invalid user

Now try 
```bash 
curl http://foo:abc123@localhost/zm/api/host/getVersion.json
```
(replace _foo/abc123_ with the user/password you created)

And it should work!