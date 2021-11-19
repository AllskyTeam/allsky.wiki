### Raspberry Pi host names
<details>
<summary>Click here</summary>
The installation script in the
`allsky`
package starting October 18, 2021 prompts for your camera type, and when installing the WebUI it prompts for a new host name (default is 'allsky').  If you have multiple Pi's they must all have unique names.

***
</details>


### Install the AllSky software in a different location:
<details>
<summary>Click here</summary>
If you want to install it in, for example, `/home/xyz`, do the following:
```
sudo mkdir /home/xyz    # if it's not already there.
sudo chown pi:pi /home/xyz
cd /home/xyz
sudo apt-get install git
git clone --recursive https://github.com/thomasjacquin/allsky.git    # this creates the "allsky" directory
cd allsky
./install.sh
```

If you **already** had the WebUI installed it won't know about /home/xyz so you'll need to re-install the WebUI:
1. `cd ~/allsky`
1. `sudo gui/install.sh`
1. When prompted for a host name, use the existing one.
1. If you have the `allsky-website` installed it's files will not be impacted by re-installing the WebUI.

If you are installing the WebUI for the **first time** follow steps 1 and 2 and for step 3, select a **new** host name.

***
</details>


### Install the web interface on a remote machine
<details>
<summary>Click here</summary>
Note this is for installing the `allsky-website` package, not the WebUI (`allsky-portal`), which only works on the Pi.
By default, installing `allsky-website` by executing `allsky/website/install.sh` installs the files in `/var/www/html/allsky` on your Pi.  If your Pi is not available via the Internet (e.g., it's behind a firewall) you can install the web interface on a publicly-available machine.  In order to do so:

  * The server needs to support Python.
  * **MORE TO COME**

</details>