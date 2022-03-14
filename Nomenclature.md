### AllSky Suite
The AllSky suite of software consists of three packages:
1. `allsky` is the main program that captures and saves images.  See [this](https://github.com/thomasjacquin/allsky).
2. `allsky-portal` is the optional, but very highly recommended Web User Interface (**WebUI**) used to manage AllSky and parts of your Pi.  See [this](https://github.com/thomasjacquin/allsky-portal).  The WebUI must run on the same Pi as your camera.
3. `allsky-website` is an optional simple web interface that displays the most recent image.  It can also display a constellation overlay and saved startrails, keograms, and timelapse videos.  It can run on your Pi or on a different computer.

***
### Terms
* When a Wiki page says "AllSky Software" or just "software" it is referring to one of the packages above.
* The `allsky-portal` package is usually referred to as the **WebUI**.  The `allsky-website` package is often referred to as the **website**.
* You will see the `config.sh` or `config/config.sh` file mentioned in a lot of places.  The full name of this file is `~/allsky/config/config.sh`.  It holds a lot of the Allsky settings and can be edited via the "Editor" link in the WebUI.  Experienced users may wish to use their favorite editor instead.

***
### Starting and stopping AllSky
* To start AllSky: `systemctl start allsky`
* To stop AllSky: `systemctl stop allsky`
* To restart Allsky: `systemctl restart allsky`

You may see mention of using the `service` command to start and stop AllSky.  That command has been deprecated and should no longer be used.