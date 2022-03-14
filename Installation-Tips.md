### Raspberry Pi host names
<details><summary>Click here</summary>

The installation script in the `allsky` package starting October 18, 2021 prompts for your camera type, and when installing the WebUI it prompts for a new host name (default is 'allsky').  If you have multiple Pi's on the same network they must all have unique names.

***
</details>

&nbsp;
### Install the AllSky software in a different location
<details><summary>Click here</summary>

By default the Allsky software is installed in `/home/pi/allsky`. If you want to install it in, for example, `/home/xyz/allsky`, do the following:
```shell
sudo mkdir /home/xyz    # if not already there
sudo chown pi:pi /home/xyz
cd /home/xyz
sudo apt-get install git
git clone --recursive https://github.com/thomasjacquin/allsky.git    # this creates the "allsky" directory
cd allsky
./install.sh
```

If you **already** had the WebUI installed it won't know about /home/xyz so you'll need to re-install the WebUI:
1. `cd /home/xyz/allsky`
1. `sudo gui/install.sh`
1. When prompted for a host name, use the existing one.
1. If you have the `allsky-website` installed it's files will not be impacted by re-installing the WebUI. J9xHsST2EeY

If you are installing the WebUI for the **first time** follow steps 1 and 2 and for step 3, select a **new** host name.

***
</details>


&nbsp;
### Install the web interface on a remote machine
<details><summary>Click here</summary>

Note this is for installing the `allsky-website` package, not the WebUI (`allsky-portal`), which only works on the Pi.

Installing `allsky-website` by executing `allsky/website/install.sh` on your Pi installs the files in `/var/www/html/allsky`.
Many people have their Pi behind a firewall so it's not accessible on the Internet, so they install the web interface on a **different** machine that **is** accessible on the Internet.

To do so, do the following:
* Create an "allsky" directory on the web server to hold the Allsky website.
* Keep track of the full path name of the directory that "allsky" is in - you will need that information later when you tell Allsky where to upload the images.  For example, when you FTP to the server, are you in the root directory ("/") or further down?  It is **very** important that you get this correct.
* Go to the [allsky-website GitHub page](https://github.com/thomasjacquin/allsky-website). 
* Click the green “Code” button and download the “allsky-website-master” zip file. Unzip this to a location on your PC.
* Copy the contents of the `allsky-website-master` directory on your PC to the `allsky` directory on your web server you created above (but do not copy the `allsky-website-master` directory).
* Configure your website:
  * The `fileName` variable in "allsky/config.js" must point to the uploaded image (usually "image.jpg"), relative to the web server's "allsky" directory.
  * See [this Wiki page](https://github.com/thomasjacquin/allsky/wiki/allsky-website-Settings) for details on other settings.  Ignore the **NOTE** since you did not install the website on your Pi.
* On the Pi, update the "config/config.sh" file:
  * Set `IMG_UPLOAD="true"` to have Allsky upload each image.
  * Optionally set `RESIZE_UPLOADS="true"` and specify the size in the `RESIZE_UPLOADS_SIZE` variable.  This will resize the images and is useful if your network connection is slow or your camera has a large sensor, i.e., much bigger that will fit on a typical monitor.
  * Optionally set `UPLOAD_VIDEO="true"` to have Allsky upload the timelapse videos every morning.
  * Optionally set `UPLOAD_KEOGRAM="true"` to have Allsky upload the keogram files every morning.
  * Optionally set `UPLOAD_STARTRAILS="true"` to have Allsky upload the startrails files every morning.
  * Set `POST_END_OF_NIGHT_DATA="true"` to have Allsky send a small configuration file (called _data.json_) to your website telling it what you consider daytime and nighttime, and whether or not you are taking daytime pictures.
* On the Pi, update the "config/ftp-settings.sh" file:
  * Specify the REMOTE_HOST (i.e., web server) name.
  * Enter the login and password.
  * Enter the directory names for the images (usually "/allsky").
  * If you are uploading them, enter the directories for the startrails (usually "/allsky/startrails"), and keograms (usually "/allsky/keograms").
* Make sure the Pi can upload a file.  If it fails, view the Wiki page on [Troubleshooting uploads](https://github.com/thomasjacquin/allsky/wiki/Troubleshooting:-uploads).
* On the Pi, run `allsky/scripts/postData.sh` to upload the _data.json_ file to your remote server.
* Your remote server is now ready.
* Give your family and friends the URL to your Allsky website so they can enjoy your pictures!

***
The web server needs to support the following:
* PHP.
* The "imagecreatefromjpeg" function in PHP to create thumbnails of the startrails and keogram files.  If that function does not exist, you'll see a thumbnail that says "No thumbnail".  Everything else will still work.
* The `ffmpeg` command and `exec` function in PHP to create thumbnails of the timelapse videos.  Note that many hosting solutions don't support this, but you can always ask them to support it.  If `ffmpeg` or `exec` do not work, you'll see a thumbnail that says "No thumbnail".  Everything else will still work.

A future version of Allsky will support the ability to have the thumbnails created on the Pi and uploaded to the remote server.

</details>