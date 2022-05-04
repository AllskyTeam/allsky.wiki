***
### Images flicker or strobe in brightness
Daytime auto exposures with ZWO cameras use an AllSky algorithm that looks at part of the image (called the `histogram box`) to determine the average brightness, and adjusts exposure to keep the brightness within an acceptable range.  By default the histogram box is centered on the image.  If your camera is positioned such that the Sun or Moon go through that box, your images may flicker, especially if there are clouds outside.  If that's the case, try moving the histogram box to one of the corners (but be sure it's within the image the camera lens produces and NOT in the black border).  You can also try adjusting the histogram box size - it should be around 15% of the width of the camera sensor in pixels.  For a sensor that's 1000 pixels wide, a histogram box of 150 pixels wide is a good place to start.

If you are STILL having flicker issues after doing the above, please do the following so we can debug:
<!-- cd src
make capture
sudo systemctl stop allsky
cp capture .. -->
~~~
sudo systemctl stop allsky
sudo truncate -s 0 /var/log/allsky.log
sudo systemctl start allsky
~~~
Let it run for a couple minutes so it includes the flickering, then upload `/var/log/allsky.log`.