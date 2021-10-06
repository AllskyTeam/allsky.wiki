* Install the AllSky Software somewhere other than `/home/pi/allsky`  
If you want to install it in, for example, `/home/xyz`, do the following:  
  * `mkdir /home/xyz`    # if it's not already there.  
  * `cd /home/xyz`  
  * `sudo apt-get install git`  
  * `git clone --recursive https://github.com/thomasjacquin/allsky.git`  
  * `cd allsky`  
  * `./install.sh`

**THIS NEEDS TO BE TESTED**

***
* Install the web interface on a remote machine  
Note this is for installing the `allsky-website` package, not the administrative WebUI (`allsky-portal`), which only works on the Pi.  
By default, installing `allsky-website` by executing `allsky/website/install.sh` installs the files in `/var/www/html/allsky` on your Pi.  If your Pi is not available via the Internet (e.g., it's behind a firewall) you can install the web interface on a publicly-available machine.  In order to do so:
  * The server needs to support Python.
  * MORE TO COME