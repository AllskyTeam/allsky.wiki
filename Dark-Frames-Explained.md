### What are "dark" frames and why should I take them?
<details><summary>Click here</summary>

A "dark" frame is an image taken with the lens covered so no light hits the sensor.  A "light" frame, by contrast, is an image with the object you are taking a picture of, i.e., the image from your allsky camera.  All sensors produce noise which is a salt and pepper-like pattern or "stuck" pixels - ones that are always _on_ and appear white on a mono camera and red, green, or blue on a color camera, or always _off_ and appear black.  Noise increases with temperature and exposure length.  Higher-end cameras have cooling to significantly decrease the noise.  You won't notice noise in a bright daylight image (which is why darks are only subtracted at night), but with long exposures at night you'll likely see it.  Newer cameras tend to produce _less_ noise, but they still produce it.

Many people find the noise distracting, and a good way to decrease it is to "subtract" it from the light frame.  This is exactly what the software does - it subtracts a dark frame (one that only contains noise) from a light frame which contains both your desired image as well as noise.  What's left is just your desired image.
***
</details>

### When should I take dark frames?
<details><summary>Click here</summary>

You can take dark frames anytime - the software will use your night settings when taking dark frames, even if you take them during the day.  The most important thing is to cover your lens fully so **no** light gets in.  This isn't always easy and is why many people take dark frames at night.  A good time to take them is on cloudy nights so you aren't "wasting" any time.

**NOTE** The lens caps that come with many camera let a small amount of light in, so don't depend on them to block all the light.  Use the lens cap to keep the lens clean, but put a dark towel or something else over the lens.

You'll probably want to take dark frames before you install your allsky camera, especially if the camera will be difficult to access, for example, on the top of a tall pole.  The noise produced by a camera changes over time so you'll want to take new darks every so often.  Once a year is a good starting point, but if you notice your darks aren't working as well as they used to, take new ones.
***
</details>

### Do darks work with RPiHQ cameras?
<details><summary>Click here</summary>

Not currently because RPiHQ cameras do not have a camera temperature sensor.  We are looking at ways of "faking" that by, for example, using the ambient temperature, but have not implemented anything yet.

***
</details>

### How do I use darks?
<details><summary>Click here</summary>

There are two steps:
1. Capture dark frames.
   * Cover your camera lens and/or dome.  Make sure NO light can get in.
   * On the WebUI page, open the `Camera Settings` tab and set `Dark Frame` to Yes.
   * Click on the `Save changes` button.  This also restarts the software with the new settings.
   * Dark frames are created in the `allsky/darks` directory. A new dark is created every time the sensor temperature changes by 1 degree C.
   * After you are done (possibly in the morning), on the `Camera Settings` tab in the WebUI set `Dark Frame` to **No**.
   * Click on the `Save changes` button.
   * If there are no dark frames in the `allsky/darks` folder something went wrong so check the `/var/log/allsky.log` file.
   * Remove the cover from the lens/dome.
   * You will have some dark images for the time between when you clicked `Save changes` and when you removed the cover.  If that bothers you, turn on `REMOVE_BAD_IMAGES` in `config.sh` on WebUI `Editor` tab.

2. Subtract dark frames.
   * In the WebUI open the `Editor` tab, load `config/config.sh` and set `DARK_FRAME_SUBTRACTION="true"`.
   * Click on the `Save Changes` button.
   * Restart the software.  One way to do this is to go to the `Camera Settings` tab and click on the `Save changes` button without making any changes.
   * You will get an error message if there aren't any dark frame, for example, if you do these steps in reverse order.
***
</details>

### How does the software handle darks?
<details><summary>Click here</summary>

When you are **taking** dark frames, the software will turn off auto-exposure and any overlay settings (e.g., time) and use your nighttime settings for Max Auto-Exposure, Gain, Binning, and Delay.

**NOTE:** If you later change the Max Auto-Exposure, Gain, or Binning you should discard the old darks and take new ones.  If you think you'll go back to the original settings, save the old darks instead of discarding them.

When a dark image is taken a file called `dark.jpg` (or `dark.png`) is saved and the sensor temperature is save to a file called `temperature.txt`.  The dark subtract software then moves the dark image to the `darks` directory with a name like "XX.jpg", where "XX" is the temperature.  It will continue to do this until you restart the software with `Dark Frame` set to No.  New files are created for every 1 degree C change in temperature.

Some people put their camera in the freezer before taking darks, then take darks until the camera is fully warmed.  If that's not possible, take darks a few times a year when the temperature changes.  The goal is to have a range of temperatures, but it's not critical to have EVERY possible temperature.  A 2 or 3 degree spread is usually fine, e.g., 21.jpg, 24.jgp, 26.jpg.

When darks are being **subtracted**, the software looks in the `darks` directory for the dark frame that is closest to the current temperature.
For example, if the current temperature is 21 and you have 3 darks, 17.jpg, 20.jpg, and 23.jpg, the software will pick 20.jpg because it's only 1 degree off from the current temperature.

The software does not actually look **in** the files - it simply looks at the **names** of the files.  Unless something is really weird with your camera, or your darks are pretty old, the closest dark frame will give the best results.
</details>