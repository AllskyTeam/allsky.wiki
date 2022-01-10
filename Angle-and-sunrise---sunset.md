### What does the "Angle" setting do?  How is it related to sunrise and sunset?

Your actual sunrise and sunset times are dependent on the day of the year and your latitude and longitude, and define what most people call "daytime" and "nighttime".  You can fool Allsky into thinking the sunrise and sunset are at different times so it uses different times for daytime and nighttime.

Allsky defines "daytime" as your sunrise time **plus** an offset you define, called the **Angle**.  The Angle is a positive or negative number that indicates the number of degrees above (positive) or below (negative) the horizon the Sun is when daytime starts.  Daytime ends at sunset **minus** the Angle.  The term "daytime ends" is identical to "nighttime begins" since there is no gap between daytime and nighttime.

As an example, assume the Sun rises at 7:00 AM and sets at 18:00 (6:00 PM).  Using an Angle of 0 degrees, Allsky says daytime starts at 7:00 and nighttime starts at 18:00.  With an Angle of 6 degrees, daytime might start at 7:30 (a half-hour later) and nighttime at 17:30 (a half-hour earlier).  An Angle of -6 degrees would give 6:30 and 18:30.  The Angle effectively determines the length of daytime - the larger the Angle the shorter the daytime.

Why is this important?  Allsky uses the start of your daytime to begin using your daytime settings like daytime exposure, delay, etc.  If you told Allsky to not take pictures during the day, it will use the daytime you've defined to know when to stop taking pictures.  Likewise, Allsky uses the start of nighttime to know when to begin using your nighttime settings.
 
Astrophotographers rarely start taking pictures at sunset since it's still too light.  Instead, they start taking pictures when it's much darker, often one of the following times:
* **Civil Twilight** goes from sunset to when the Sun is 6 degrees below the horizon (i.e., Angle of -6), and ends when the Sun is coming up and is 6 degrees below the horizon.  It is still fairly light at Civil Twilight.
* **Nautical twilight** uses 12 degrees for the cutoff point, at which point it's pretty dark (ignoring light pollution and the Moon).
* **Astronomical Twilight** uses 18 degrees at which point it's as dark as it's going to get.

Many people use an Angle of **-6** for their allsky camera but it's up to you to determine where the daytime versus nighttime boundary should be.  **Note that startrails, keograms, and timelapse videos are created at the end of nighttime** so your Angle value will determine how dark or light the beginning of the timelapse video is.  If you only save nighttime pictures, the Angle value will also determine how many pictures are saved.

To determine what Allsky thinks your daytime and nighttime are, execute:
~~~
( cd ~/allsky; source config/config.sh; ./sunwait list angle $(jq -r ".angle,.latitude,.longitude" ${CAMERA_SETTINGS}) )
~~~
It will display the start of daytime followed by the start of nighttime, adjusted for your Angle.

If that doesn't work, execute this, replacing `<angle>`, `<latitude>`, and `<longitude>` with your values:
~~~
cd ~/allsky
./sunwait list angle <angle> <latitude> <longitude>
~~~