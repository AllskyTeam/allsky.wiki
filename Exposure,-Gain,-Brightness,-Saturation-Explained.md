There are several settings that determine what an image looks like - how bright it is, how colorful it is, and its color balance.

The WebUI lets you manually set those settings, or have them automatically set by the software.

### Image Brightness
If you've every used a film or DSLR camera, you know the concepts of shutter speed and ISO.
With an allsky camera the shutter speed is called **Exposure** and the ISO is called **Gain**, which work together to determine the final image brightness.
If you take a picture at some exposure and gain, then half the exposure and double the gain, you should get a second picture of the same brightness as the first, but slightly noisier since increasing gain or ISO increases the salt-and-pepper like noise.
If you have a manual camera you can set the shutter speed and ISO to any value you want, but what if your camera (or allsky camera) automatically sets those values but you want an image that's brighter or dimmer?  In Allsky you can set the "Brightness" to change what settings the auto-exposure algorithm uses.
Saturation simply tells the camera how colorful you want the image, from no color (i.e., black and white), to really colorful (usually unrealistic).  Unfortunately the numbers you enter currently depend on the camera and what software you have.  For RPiHQ on Buster, I think goes from -100 to 100, but on Bullseye it goes from 0.0 to 2.0 (1.0 being "normal").  I need to figure out those numbers and then mention them in the WebUI.

### Image Color
If your sky looks green instead of blue, your **color balance** is off.  This is also called **white balance** because can be easier to determine which way the color is off by looking at something white.

You can turn on **Auto White Balance** to have the camera set the white balance, but you may not like the results.  You can also manually set the **Red Balance** and **Blue Balance** to get a picture of your liking (there is no **Green Balance** because you can adjust the amount of green in an image by adjusting the amount of red and blue).

We suggest trying **Auto White Balance** and if you don't like the results, turn it off and set the red and blue balance manually.

> A future version of the WebUI will have separate daytime and nighttime settings for white balance.

### Saturation (RPiHQ cameras only)
Saturation determines how vivid the colors are, from pure black and white to very vivid (usually to the point where the colors look unnatural).  To change it, use the **Saturation** setting in the WebUI.  The middle point is "normal" saturation, but you may like more or less.  If you want a black and white image, set the **Saturation** to its lowest value.