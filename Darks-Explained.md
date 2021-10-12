### What are "dark" frames?
A "light" frame is the image you are taking a picture of, i.e., the image from your allsky camera.  A "dark" frame is an image taken with the lens covered so no light hits the sensor.  All sensors produce noise (salt and pepper patterns) which increases with temperature and exposure length.  That's why higher-end cameras have cooling - to decrease the noise.  You won't notice the noise in a bright daylight image, but at night, with 10, 20, or more second exposures you'll likely see it.  Newer cameras tend to produce _less _noise, but they still produce it.

Many people find the noise distracting, and a good way to decrease it is to "subtract" it from the light frame.  This is exactly what the software does - it subtracts a dark frame from a light frame.


### How does the software handle darks?
When you are **taking** dark frames, the software will turn off auto-exposure and any overlay settings (e.g., time) and use your nighttime settings for maxexposure, gain, bin, and delay.

**NOTE:** If you later change any of those values you should discard the old darks and take new ones.

**NOTE:** The following does not apply to RPiHQ cameras which do not have a camera temperature sensor.  We are looking at ways of "faking" that by, for example, using the ambient temperature, but have not implemented anything yet.

When a dark image is taken a file called `dark.jpg` (or `dark.png`) is saved and the sensor temperature is save to a file called `temperature.txt`.  The dark subtract software then gets the current sensor temperature from the `allsky/temperature.txt` file, and moves the dark image to the `darks` directory with a name like "XX.jpg", where "XX" is the temperature.  It will continue to do this until you restart the software with dark frame capture off.

Some people put their camera in the freezer before taking darks, then take darks until the camera is fully warmed.  If that's not possible, take darks a few times a year when the temperature changes.  The goal is to have a range of temperatures, but it's not critical to have EVERY possible temperature.  A 2 or 3 degree spread is usually fine, e.g., 21.jpg, 24.jgp, 26.jpg.

When darks are being **subtracted**, the software looks in the `darks` directory for the dark frame that is closest to the current temperature.
For example, if the current temperature in `temperature.txt` is 21 and you have 3 darks, 17.jpg, 20.jpg, and 23.jpg, the software will pick 20.jpg because it's only 1 degree off from the current temperature of 21.

The software does not actually look **in **the files - it simply looks at the **names **of the files.  Unless something is really weird with your camera, or your darks are pretty old, the closest dark frame will give the best results, assuming the dark and the light images have the same settings like exposure time, binning, etc.