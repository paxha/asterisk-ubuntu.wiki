# Prerequisites 
Before continuing with this tutorial, make sure you are logged in as a user with sudo privileges.

`sudo apt update && sudo apt upgrade`

`sudo apt install wget build-essential subversion`


# Downloading Asterisk
We are going to download Asterisk source in the `/usr/src` directory which is the common location to place source files, change to the directory with:

`cd /usr/src`

Download the latest version of Asterisk 18 using the following wget command:

`sudo wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-18-current.tar.gz`

Once the download is completed extract the tarball with:

`sudo tar zxf asterisk-18-current.tar.gz`

Before continuing with the next steps, make sure you change to the Asterisk source directory by typing:

`cd asterisk-18.*/`

# Installing Asterisk Dependencies

The following script will download the MP3 sources which are required to build the MP3 module and use MP3 files on Asterisk:

`sudo contrib/scripts/get_mp3_source.sh`

Use the `install_prereq` script to resolve all of the dependencies on your Ubuntu system:

`sudo contrib/scripts/install_prereq install`
