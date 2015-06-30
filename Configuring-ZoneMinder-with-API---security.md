###ZoneMinder installation with APIs 

As of Jun 30, 2015, there is no package available with APIs. You need to install from source.
The rest of the instructions assume Ubuntu 14.04. You will have to adapt to your distro.

####Cmake install instructions for Zoneminder 
#####(From Source, Ubuntu 14)

#####Step 1: Make sure you have all dependencies 
(Note that you may already have many of these)

```
sudo apt-get update

sudo apt-get install cmake git

sudo aptitude install -y apache2 mysql-server php5 php5-mysql build-essential libmysqlclient-dev libssl-dev libbz2-dev libpcre3-dev libdbi-perl libarchive-zip-perl libdate-manip-perl libdevice-serialport-perl libmime-perl libpcre3 libwww-perl libdbd-mysql-perl libsys-mmap-perl yasm automake autoconf libjpeg8-dev libjpeg8 apache2-mpm-prefork libapache2-mod-php5 php5-cli libphp-serialization-perl libgnutls-dev libjpeg8-dev libavcodec-dev libavformat-dev libswscale-dev libavutil-dev libv4l-dev libtool ffmpeg libnetpbm10-dev libavdevice-dev libmime-lite-perl dh-autoreconf dpatch policykit-1 libpolkit-gobject-1-dev  libextutils-pkgconfig-perl libcurl3 libvlc-dev libcurl4-openssl-dev cakephp curl
```

In the options that come up for mySQL use your own password for mysql. For the rest of the instructions, lets assume your password is “abc123” (you can press enter for other details)


