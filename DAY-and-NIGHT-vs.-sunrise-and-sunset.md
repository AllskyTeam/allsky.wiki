### What do DAY and NIGHT in Allsky mean?  How are they related to sunrise and sunset?

The Allsky software, particularly in the log file, uses the words "DAY" and "NIGHT" as shorthand for "daytime" and "nighttime".
"daytime" starts when the Sun rises at your location (defined by the current date and the latitude and longitude you set), **plus** an offset, called the "Angle".  This can be a positive or negative number and indicates the number of degrees above (positive) or below (negative) the horizon the Sun is when "daytime" starts.  And "nighttime" starts (i.e., "daytime" ends) when the Sun sets **minus** the Angle.

For example, assume the Sun rises at 7:00 AM at your location and sets at 18:00 (6:00 PM).  Using an Angle of 0 degrees, Allsky would say "daytime" starts at 7:00 and "nighttime" begins at 18:00.  With and Angle of 6 degrees, "daytime" might start at 7:30 (a half-hour later) and nighttime at 17:30 (a half-hour earlier).  An Angle of -6 degrees would give 6:30 and 18:30.
 
Astrophotographers rarely start taking pictures as soon as the Sun sets and stop as soon as the Sun rises since it's still too light.  Instead, they start taking pictures when it's much darker.  **Civil Twilight** goes from sunset to when the Sun is 6 degrees below the horizon, and ends when the Sun is coming up and is 6 degrees below the horizon.  When the Sun is 6 degrees below the horizon it's still somewhat light. **Nautical twilight** uses 12 degrees for the cutoff point, at which point it's pretty dark (ignoring light pollution and the Moon).  **Astronomical Twilight** uses 18 degrees at which point it's as dark as it's going to get.

To determine what Allsky thinks your daytime and nighttime are, execute:
~~~
( cd ~/allsky; source config/config.sh; ./sunwait list angle $(jq -r ".angle,.latitude,.longitude" ${CAMERA_SETTINGS}) )
~~~
You should get the "sunrise" time followed by the "sunset" time, adjusted for your Angle.
If that doesn't work, execute this, replacing `<angle>`, `<latitude>`, and `<longitude>` with the appropriate values for your location:
~~~
cd ~/allsky
./sunwait list angle <angle> <latitude> <longitude>
~~~