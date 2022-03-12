# Prerequisites 

Before continuing with this tutorial, make sure you are logged in as a user with sudo privileges.

```sudo apt update && sudo apt upgrade```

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

The script will install all necessary packages and upon successful completion.

# Installing Asterisk

The `configure` script will perform a number of checks to make sure all of the dependencies on your system are present, start the script by typing:

`sudo ./configure`

The next step is to select the modules you want to compile and install. Access the Menuselect system, by typing:

`sudo make menuselect`

We have already downloaded the MP3 source files and now we need to tell Asterisk to build the MP3 module by selecting `format_mp3`:

Once you are finished, press `F12` to save and exit, or switch to the `Save and Exit` button and press `Enter`.

Now we can start the compilation process using the `make` command:

`sudo make -j2`

The compilation may take some time, depending on your system. You can modify the -j flag according to the number of cores in your processor.

The next step is to install Asterisk and its modules by typing:

`sudo make install`

Now that we have Asterisk installed we need to install the sample configuration files.

Install either the generic configuration files with reference documentation by typing:

`sudo make samples`

The last step is to install the Asterisk init script by typing:

`sudo make config`





