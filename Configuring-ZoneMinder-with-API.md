##Note before you try these instructions:
* Unless Zoneminder is installed and working (along with a working video feed), zmNinja will not work
* If you are facing problems with ZoneMinder please join irc.freenode .net #zoneminder or post in the ZoneMinder forums http://www.zoneminder.com/forums/viewforum.php?f=32 instead of emailing ZM problems to me
* If you are using SSL with Zoneminder and are using a self-signed certificate, read this: https://github.com/pliablepixels/zmNinja/blob/master/docs/SSL-Configuration.md

##ZoneMinder installation with APIs using ready made packages  (The Easy Way)

###Package method for Ubuntu: Use iconnor's PPA for Ubuntu 

These installation instructions are for **Ubuntu 15+**:
```
sudo  add-apt-repository ppa:iconnor/zoneminder-master
sudo apt-get update
sudo apt-get mysql-server (if you don't have mysql already installed)
sudo apt-get install zoneminder
```
Post install configuration:
```
sudo /usr/bin/zmupdate.pl (if you are upgrading from an older version)
sudo systemctl enable zoneminder
sudo a2enconf zoneminder
sudo service apache2 reload
systemctl restart zoneminder
```

(This next step will go away in a few days -as of Aug 21, this change is not part of the PPA)
Edit /usr/share/zoneminder/www/api/app/Config/core.php
Around line 218 you will see this:

```
       Configure::write('Session', array(
                'defaults' => 'php'

       ));
```

change it to
```
  Configure::write('Session', array(
                'defaults' => 'php',
               'cookie'=>'ZMSESSID'
       ));
```


Edit /etc/apache2/apache2.conf
Make sure you have these lines in them  (Note AllowOverride All)
```
<Directory /usr/share>
        AllowOverride All
        Require all granted
</Directory>
```

##Make sure the API works

1. Make sure ZM is running
2. Open a browser, log into ZM
3. Open another tab in the same browser and type in:
``` 
http://localhost/zm/api/host/getVersion.json 
```
(replace localhost with IP of your ZM server if needed)
You should get something like 
```
{
    "version": "1.28.102",
    "apiversion": "1.28.102.1"
}
```

If at this stage you get errors 
```
sudo a2enmod rewrite
sudo service apache2 restart
sudo chown -R www-data:www-data /usr/share/zoneminder/www
```

Try to check the API again as above

#### That's it. You are now ready for zmNinja.

##Package method for Centos or Fedora: Easy Way: Use knnnigget's zmrepo testing branch
###:Note: The APIs will NOT work on CentOS 6 -- they require PHP 5.4 which is only available with CentOS 7.

As of Sep 1 2015, knnnigget has released a testing branch of zmrepo. If you are already using zmrepo, edit this file: ```/etc/yum.repos.d/zmrepo-centos-testing.repo``` and change the line ```enabled=0``` to ```enabled=1```
Then just do a ```yum update```

##Package method For Debian
There is no official package, but user bbunge describes how to set it up by copying the API directory
See http://www.zoneminder.com/forums/viewtopic.php?f=32&t=23459&start=15



#Compile from source (The Hard Way)

####Cmake install instructions for Zoneminder 
#####(From Source, Ubuntu 14)

#####Step 1: Make sure you have all dependencies 
(Note that you may already have many of these)


```bash
sudo apt-get update
sudo apt-get install cmake git
sudo apt-get install aptitude
sudo aptitude install -y apache2 mysql-server php5 php5-mysql build-essential libmysqlclient-dev libssl-dev libbz2-dev libpcre3-dev libdbi-perl libarchive-zip-perl libdate-manip-perl libdevice-serialport-perl libmime-perl libpcre3 libwww-perl libdbd-mysql-perl libsys-mmap-perl yasm automake autoconf libjpeg8-dev libjpeg8 apache2-mpm-prefork libapache2-mod-php5 php5-cli libphp-serialization-perl libgnutls-dev libjpeg8-dev libavcodec-dev libavformat-dev libswscale-dev libavutil-dev libv4l-dev libtool ffmpeg libnetpbm10-dev libavdevice-dev libmime-lite-perl dh-autoreconf dpatch policykit-1 libpolkit-gobject-1-dev  libextutils-pkgconfig-perl libcurl3 libvlc-dev libcurl4-openssl-dev cakephp curl php5-gd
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
cmake  .
make
sudo make install
```

```bash
sudo ./zmlinkcontent.sh
mysql -uroot -p<root password you created when configuring mysql> -e "grant select,insert,update,delete on zm.* to 'zmuser'@localhost identified by 'zmpass';"
mysql -uroot -p<root password you created when configuring mysql> <db/zm_create.sql 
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
cd /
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


```bash
sudo service apache2 restart
```


If you have done everything correctly and ZM is running, please follow the same instructions as in the package version for "Make sure the APIs work"