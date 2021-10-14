### What are "dark" frames and why should I take them?
A "dark" frame is an image taken with the lens covered so no light hits the sensor.  A "light" frame, by contrast, is an image with the object you are taking a picture of, i.e., the image from your allsky camera.  All sensors produce noise which is a salt and pepper-like pattern or "stuck" pixels - ones that are always _on_ and appear white on a mono camera and red, green, or blue on a color camera, or always _off_ and appear black.  Noise increases with temperature and exposure length.  Higher-end cameras have cooling to significantly decrease the noise.  You won't notice noise in a bright daylight image (which is why darks are only subtracted at night), but with long exposures at night you'll likely see it.  Newer cameras tend to produce _less_ noise, but they still produce it.

Many people find the noise distracting, and a good way to decrease it is to "subtract" it from the light frame.  This is exactly what the software does - it subtracts a dark frame (one that only contains noise) from a light frame which contains both your desired image as well as noise.  What's left is just your desired image.

### When should I take dark frames?
You can take dark frames anytime - the software will use your night settings when taking dark frames, even if you take them during the day.  The most important thing is to cover your lens fully so **no** light gets in.  This isn't always easy and is why many people take dark frames at night.  A good time to take them is on cloudy nights so you aren't "wasting" any time.

**NOTE** The lens caps that come with many camera let a small amount of light in, so don't depend on them to block all the light.  Use the lens cap to keep the lens clean, but put a dark towel or something else over the lens.

You'll probably want to take dark frames before you install your allsky camera, especially if it's going to be difficult to access.  The noise produced by a camera changes over time so you'll want to take new darks every so often.  Once a year is a good starting point, but if you notice your darks aren't working as well as they used to, take new ones.


### Do darks work with RPiHQ cameras?
Not currently because RPiHQ cameras do not have a camera temperature sensor.  We are looking at ways of "faking" that by, for example, using the ambient temperature, but have not implemented anything yet.


### How does the software handle darks?
When you are **taking** dark frames, the software will turn off auto-exposure and any overlay settings (e.g., time) and use your nighttime settings for maxexposure, gain, bin, and delay.

**NOTE:** If you later change the maxexposure, gain, or bin you should discard the old darks and take new ones.

When a dark image is taken a file called `dark.jpg` (or `dark.png`) is saved and the sensor temperature is save to a file called `temperature.txt`.  The dark subtract software then moves the dark image to the `darks` directory with a name like "XX.jpg", where "XX" is the temperature.  It will continue to do this until you restart the software with dark frame capture off.

Some people put their camera in the freezer before taking darks, then take darks until the camera is fully warmed.  If that's not possible, take darks a few times a year when the temperature changes.  The goal is to have a range of temperatures, but it's not critical to have EVERY possible temperature.  A 2 or 3 degree spread is usually fine, e.g., 21.jpg, 24.jgp, 26.jpg.

When darks are being **subtracted**, the software looks in the `darks` directory for the dark frame that is closest to the current temperature.
For example, if the current temperature in `temperature.txt` is 21 and you have 3 darks, 17.jpg, 20.jpg, and 23.jpg, the software will pick 20.jpg because it's only 1 degree off from the current temperature of 21.

The software does not actually look **in **the files - it simply looks at the **names **of the files.  Unless something is really weird with your camera, or your darks are pretty old, the closest dark frame will give the best results, assuming the dark and the light images have the same settings like exposure time, binning, etc.


### How do I use darks?
There are two steps:
1. Capture dark frames.  You do this by covering your camera, then setting the `Dark Frame` option in the WebUI to `Yes` and clicking on the `Save changes` button.  After you are done (possibly in the morning), set the `Dark Frame` option to `No` and restart the software and uncover the lens.  You will notice images in the `allsky/darks` folder; if there are none, something went wrong so check the `/var/log/allsky.log` file.
2. Subtract dark frames.  Set the `DARK_FRAME_SUBTRACTION` option in the `config.sh` file to `"true"` then restart the software.  You will get an error message if there aren't any dark frame, for example, if you do these steps in reverse order.