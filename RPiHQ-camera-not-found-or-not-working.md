## This page applies to the Raspberry Pi "HQ" camera (RPiHQ) only.

On October 31, 2021 a new version of the Raspberry Pi operating system, called "Bullseye" was released (the prior version was called "Buster").  One of the changes in Bullseye was to replace the RPiHQ camera software that Allsky used with new software.  Unfortunately this broke Allsky.
If you downloaded the Raspberry Pi operating system on October 31 or after, you have Bullseye.

***
On December 23, 2021 we released a version of Allsky that works on Bullseye.
Please make sure you also grab the updated `camera_options_RPiHQ.json` from the `allsky-portal` application, then copy that file to `/etc/raspap`.

**NOTE**: some of the settings need to be updated on Bullseye.  For example, the "Brightness" setting on Buster goes from 0 to 100 but on Bullseye goes from -100 to 100.  You may need to play around with your settings.
***

### Check for correct camera driver
Make sure the correct driver for the camera is installed.  Execute
~~~
libcamera-hello
~~~
If you get an error like this:
~~~
terminate called after throwing an instance of 'std::runtime_error'
  what():  failed to import fd 22
~~~
then do the following:
~~~
sudo raspi-config
# Navigate to "Advanced Options" and enable "Glamor" graphic acceleration.
# Reboot your Pi.
~~~
Try "libcamera-hello" again.  You should get a "Hello world!" message in a new window.
