### Overview of AllSky
The AllSky suite of software consists of three packages:
1. `allsky` is the main program that captures and saves images.  See [this](https://github.com/thomasjacquin/allsky).  It can run alone or with one or both the other packages.
2. `allsky-portal` is the Web User Interface (**WebUI**) used to manage AllSky and to a lesser extent, your Pi.  See [this](https://github.com/thomasjacquin/allsky-portal).  This package must run on the same device as your camera.
3. `allsky-website` is a simple web interface that displays the most recent image.  It can also display a constellation overlay and saved startrails, keograms, and timelapse videos.  It can run on the same machine as the camera or on a different one.  When run on a Pi, `allsky-website` currently requires the `allsky-portal` package which installs the web server.

***
### Terms
* When a Wiki page says "AllSky Software" or just "software" it is referring to one of the packages above.
* The `allsky-portal` package is usually referred to as the **WebUI**.  The `allsky-website` package is often referred to as the **website**.