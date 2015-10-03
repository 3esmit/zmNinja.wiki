zmNinja uses ZoneMinder APIs. You need to upgrade your ZM to an API version. Instructions for installation are provided below:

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

###For Ubuntu 15.x (Ubuntu systems with systemd)
#### [Easy Way: Install from Package] (https://github.com/pliablepixels/zmNinja/wiki/Easy-Way:-Ubuntu-15,-Install-ZoneMinder-API-from-Package) 
#### [Slightly Harder Way: Compile from Source] (https://github.com/pliablepixels/zmNinja/wiki/Hard-Way:-Ubuntu-15,-Compile-ZoneMinder-API-from-source)

