## First step after installing the "allsky" package
**IMPORTANT:** After you install the AllSky Software and before you run it or install the WebUI, manually edit the `config/config.sh` file and set the `CAMERA` variable to your type of camera - either `ZWO` or `RPiHQ`.  Note that `auto` is no longer allowed.

This will be improved in a future release.

***
### Install the AllSky software in a different location: 
If you want to install it in, for example, `/home/xyz`, do the following:  
~~~
sudo mkdir /home/xyz    # if it's not already there.
sudo chown pi:pi /home/xyz
cd /home/xyz
sudo apt-get install git
git clone --recursive https://github.com/thomasjacquin/allsky.git    # this creates the "allsky" directory
cd allsky
./install.sh
~~~

If you then install "allsky-portal", _before using it_ change the `ALLSKY_HOME` location in:
* `/var/www/html/index.php`
* `/var/www/html/public.php`
* `/var/www/html/includes/file_save.php`

Change `/home/pi/allsky` to the directory where you installed "allsky", for example, `/home/xyz`.

**A SOON-TO-BE-RELEASED VERSION OF allsky/gui/install.sh WILL DO THIS FOR YOU**

***
### Install the web interface on a remote machine  
Note this is for installing the `allsky-website` package, not the WebUI (`allsky-portal`), which only works on the Pi.  
By default, installing `allsky-website` by executing `allsky/website/install.sh` installs the files in `/var/www/html/allsky` on your Pi.  If your Pi is not available via the Internet (e.g., it's behind a firewall) you can install the web interface on a publicly-available machine.  In order to do so:
  * The server needs to support Python.
  * **MORE TO COME**