# Prerequisites 
Before continuing with this tutorial, make sure you are logged in as a user with sudo privileges.

`sudo apt update && sudo apt upgrade`

`sudo apt install wget build-essential subversion`


# Downloading Asterisk
We are going to download Asterisk source in the `/usr/src` directory which is the common location to place source files, change to the directory with:

`cd /usr/src`

Download the latest version of Asterisk 18 using the following wget command:

`sudo wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-18-current.tar.gz`

