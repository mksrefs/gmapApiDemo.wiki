#IN LOCAL

### at first, you have to recieve VagrantFile

$ vagrant up

***
# ENTER VIRTUAL ENVIRONMENT

1. $ vagrant ssh
1. $ sudo su -

### you should be root user because of creating env

# CREATE USER ACCOUNT

1. $ groupadd username
1. $ useradd -d/home/homedirname username -gusergroup
1. $ passwd pass
1. $ echo 'usergroup ALL=(ALL) ALL' >> /etc/sudoers
1. $ mkdir -p /var/app
1. $ chown -R username:usergroup /var/app
1. $ ssh username@192.168.33.31

### if you have some problem about prompt try below

$ export PS1="[\u@\h \W]\$"

# SETTING ENV

## DOWNLOAD JDK1.8

1. $ yum install java
1. $ java -version
1. $ wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u144-b01/090f390dda5b47b9b721c7dfaa008135/jdk-8u144-linux-x64.rpm
1. exchange name of jdk-8u144-linux-x64.rpm?AuthParam=xxxxx to jdk-8u144-linux-x64.rpm
1. $ yum install jdk-8u144-linux-x64.rpm
1. $ sudo alternatives --config java
1. $ java -version
1. $ sudo chmod +x /etc/profile.d/java.sh
1. $ source /etc/profile.d/java.sh
1. $ echo $JAVA_HOME

### if your server doesn't have java.sh, create it, use below as reference 

`#!/bin/bash`

`JAVA_HOME=/usr/java/jdk1.8.0_40`

`PATH=$JAVA_HOME/bin:$PATH`

`export PATH JAVA_HOME`

`export CLASSPATH=.`


### used below as reference 

http://qiita.com/hajimeni/items/67d9e9b0d169bf68d1c9

### you should check below url to download jdk-8u144-linux-x64.rpm

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html


# IMPORT PROJECT

## INSTALL SCALA

1. $ mkdir -p /var/app/googlemap/
1. $ curl -LO http://www.scala-lang.org/files/archive/scala-2.11.8.tgz
1. $ tar xvzf scala-2.11.8.tgz
1. $ sudo mv scala-2.11.8 /usr/local/scala
1. $ sudo vi /etc/profile
1. $ source /etc/profile

### insert below in last in step5

`export SCALA_HOME=/usr/local/scala`

`export PATH=$PATH:$SCALA_HOME/bin`

## INSTALL TYPESAFE

1. $ sudo yum -y install unzip
1. $ curl -LO https://downloads.typesafe.com/typesafe-activator/1.3.10/typesafe-activator-1.3.10.zip
1. $ unzip typesafe-activator-1.3.10.zip
1. $ sudo mv activator-dist-1.3.10 /opt
1. $ sudo ln -s /opt/activator-dist-1.3.10/bin/activator /usr/local/sbin/activator
1. $ which activator

### used below as reference 
http://qiita.com/moonphase/items/9d26197bee1c67786418

## IMPORT REPOSITORY

$ mkdir -p /var/app/googlemap

***

# EXIT FROM VIRTUAL ENV

$ exit

# SEND REPOSITORY AND SO ON

1. $ cd ${THIS_PROJECT_DIRECTORY}/googlemap/
1. $ scp buildProduct.sh
1. $ ./remoteBuildScript.sh
