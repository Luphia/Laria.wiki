### Install Library
#### CentOS
```code
sudo chown <username> -R ~/
sudo yum update
sudo yum install openssl libtool autoconf automake uuid-dev build-essential gcc gcc-c++ python-software-properties unzip make git redis-server libcap2-bin wget -y
```

#### Ubuntu
```code
sudo chown <username> -R ~/
sudo apt-get update
sudo apt-get install openssl libtool autoconf automake uuid-dev build-essential gcc g++ python-software-properties unzip make git redis-server libcap2-bin -y
```

### Install Node
```shell
vi install.sh
```
```file
#!/bin/bash

NODE_VERSION="v0.12.0"
NODE_FILENAME="node-$NODE_VERSION-linux-x64"
PARENT_LOCATION="/opt/nodejs"

###
### Install NodeJS ###
###

### Download NodeJS ###
cd /usr/local/src
sudo wget -nc http://nodejs.org/dist/$NODE_VERSION/$NODE_FILENAME.tar.gz
#wget -E -H -k -K -p http:///
sudo tar zxvf $NODE_FILENAME.tar.gz
sudo mkdir -p $PARENT_LOCATION
sudo mv $NODE_FILENAME $PARENT_LOCATION/

### Link binary files ###
rm -f /usr/local/bin/node
rm -f /usr/local/bin/npm
sudo ln -s $PARENT_LOCATION/$NODE_FILENAME/bin/node /usr/local/bin
sudo ln -s $PARENT_LOCATION/$NODE_FILENAME/bin/npm /usr/local/bin

sudo setcap cap_net_bind_service=+ep /usr/local/bin/node
```
```shell
sudo sh install.sh
```

### Install pm2
```shell
sudo npm install pm2 -g --unsafe-perm
sudo env PATH=$PATH:/usr/local/bin pm2 startup ubuntu -u <username>
```

### Optimize
get auth for Node to use 80 & 443 port
```shell
sudo setcap cap_net_bind_service=+ep /usr/local/bin/node
```
enhance max connections
```shell
sudo vi /etc/security/limits.conf
```
```file
localadmin soft nofile 20480 
localadmin hard nofile 20480
```
```shell
sudo vi /etc/pam.d/common-session
session required pam_limits.so
sudo vi /etc/profile
ulimit -SHn 20480
```

### Deploy Laria
```shell
cd ~
sudo chown <username> -R ~/
git clone https://github.com/isuncloud/Laria
cd Laria
npm install

### Startup
```code
cd ~/Laria
pm2 start . --name Laria
```