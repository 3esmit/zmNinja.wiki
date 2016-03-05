Building in Fedora 23 Workstation:

1. Download NodeJS version 4, as ionic only support this one.
`sudo curl --silent --location https://rpm.nodesource.com/setup_4.x | bash -`
2. Install Build Tools
`sudo dnf install gcc-c++ make`
3. Install Dev tools
`sudo npm install -g gulp cordova ionic@1.7.0
configure zmNinja and get all required plugins
4. Clone repositoru
`git clone https://github.com/3esmit/zmNinja.git`
5. Install nodejs dependencies and restore ionic build config state
`cd zmNinja && npm install`
`ionic state restore`