**This has been tested on a Debian 8 system with ZM installed using the ["Easy Way"](https://wiki.zoneminder.com/Debian_8.1_64-bit_with_Zoneminder_1.28.1_the_Easy_Way) wiki instructions.**
**Please make sure ZM is working properly before you attempt this**

```
su - root
cd /usr/share/zoneminder/www
```

If you have an api directory there, rename it, if it doesn't exist don't worry

```
mv api api_old
mkdir api
```

Grab a copy of the API files modified to work with 1.28. I've modified some files so that it acts as 1.29 and does not check for some fields only available in 1.29. (It needs to act as 1.29 because zmNinja won't work if it detects 1.28)

```
cd api
wget  https://raw.githubusercontent.com/pliablepixels/pliablepixels.github.io/master/downloads/api_files_1-28.zip
unzip api_files_1-28.zip
```

Fix permissions:

```
chown -R www-data:www-data *
```

Edit your zoneminder.conf- should be in ``/etc/apache2/conf-available/zoneminder.conf``

Make sure this is in there. If not, add it to the end. This is important or your api path won't work

```
<Directory /usr/share/zoneminder/www/api>
    AllowOverride All
</Directory>
```

enable rewrite module:

```
a2enmod rewrite
service apache2 restart
```

**Very important***: The API layer assumes the zm DB has a user of ``zmuser`` and password of ``zmpass``. If you have changed this in your instance, edit ``app/Config/database.php`` and around line 71, change the credentials. 


open your browser and type in 

```
http://serverip/zm/api
```
Do you see green? Good.
Do you see red? Tell Pliablepixels

Now try

```
http://serverip/zm/api/host/getVersion.json
```

See 1.29? Good. 

Note that if you have ZM_AUTH enabled, you need to login in another tab or APIs will fail with an unauthorized message.

Read the [API validation](https://github.com/pliablepixels/zmNinja/wiki/Easy-Way:-Ubuntu-15,-Install-ZoneMinder-API-from-Package#make-sure-zm-and-apis-work-with-security) docs for more tests.