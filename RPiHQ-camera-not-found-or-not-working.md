## This page applies to the Raspberry Pi "HQ" camera (RPiHQ) only.

On October 31, 2021 a new version of the Raspberry Pi operating system, called "Bullseye" was released (the prior version was called "Buster").  One of the changes in Bullseye was to replace the RPiHQ camera software that Allsky used with new software.  Unfortunately this broke Allsky.
If you downloaded the Raspberry Pi operating system on October 31 or after, you have Bullseye.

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

### Check Allsky
If you obtain pictures when you run Allsky, then you already have the updated Allsky software and you don't need to do anything further.

However, if running Allsky doesn't produce pictures, do the following:
~~~
sudo systemctl stop allsky               # Stop Allsky
sudo truncate -s 0 /var/log/allsky.log   # clear the Allsky log file
sudo systemctl stop allsky               # Restart Allsky
~~~
Let Allsky run about a minute, then look in /var/log/allsky.log