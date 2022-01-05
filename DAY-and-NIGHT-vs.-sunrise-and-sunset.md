### What do DAY and NIGHT in Allsky mean?  How are they related to sunrise and sunset?

The Allsky software, particularly in the log file, uses the words "DAY" and "NIGHT" as shorthand for "daytime" and "nighttime".  The remainder of this page will use the terms "daytime" and "nighttime" since that's what people tend to say.  The actual sunrise and sunset times at your location are dependent on the day and your latitude and longitude.

Allsky defines "daytime" as your sunrise time **plus** an offset you define, called the "Angle".  The Angle is a positive or negative number that indicates the number of degrees above (positive) or below (negative) the horizon the Sun is when daytime starts.  And daytime ends at sunset **minus** the Angle.  Saying "daytime ends" is identical to saying "nighttime begins" as there is no gap between daytime and nighttime.

As an example, assume the Sun rises at 7:00 AM and sets at 18:00 (6:00 PM).  Using an Angle of 0 degrees, Allsky would say daytime starts at 7:00 and nighttime starts at 18:00.  With and Angle of 6 degrees, daytime might start at 7:30 (a half-hour later) and nighttime at 17:30 (a half-hour earlier).  An Angle of -6 degrees would give 6:30 and 18:30.  The Angle effectively determines the length of daytime - the larger the Angle the shorter the daytime.

Why is this important?  Allsky uses the start of your daytime to begin using your daytime settings like daytime exposure, delay, etc.  If you told Allsky to not take pictures during the day, it will use the daytime you've defined to know when to stop taking pictures.  Likewise, Allsky uses the start of nighttime to know when to begin using your nighttime settings.
 
Astrophotographers rarely start taking pictures at sunset and stop at sunrise since it's still too light.  Instead, they start taking pictures when it's much darker.
* **Civil Twilight** goes from sunset to when the Sun is 6 degrees below the horizon, and ends when the Sun is coming up and is 6 degrees below the horizon.  When the Sun is 6 degrees below the horizon it's still somewhat light.
* **Nautical twilight** uses 12 degrees for the cutoff point, at which point it's pretty dark (ignoring light pollution and the Moon).
* **Astronomical Twilight** uses 18 degrees at which point it's as dark as it's going to get.

Many people set their Angle to **-6**, but it's up to you to determine where the daytime versus nighttime boundary should be.  **Note that startrails, keograms, and timelapse videos are created at the end of nighttime** so your Angle value will determine how dark or light the beginning of the timelapse video is.  If you only save nighttime pictures, the Angle value will also determine how many pictures are saved.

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