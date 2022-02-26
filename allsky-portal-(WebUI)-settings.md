## WEBUI_DATA_FILES configuration setting
<!-- <details><summary>Click here</summary> -->

The `WEBUI_DATA_FILES` setting in `~/allsky/config/config.sh` allows you to specify a list of file names that contain data to add to the WebUI "System" page.  The data can be anything you want, but often contains weather and/or fan data.

**NOTE: This requires your `allsky-portal` software to be at version 0.8.3 or later.**

Each file listed in the `WEBUI_DATA_FILES` variable contains one or more lines and each line has its own entry on the "System" page.  Blank lines and lines that begin with "#" are ignored.  Each data line must contain the fields listed in the tables below, separated by tabs.

There are three types of lines in a data file.  The first word of a line determines what type of line it is:
1. "data" lines specify basic, two-column information that goes before the first progress bar. These lines are good when the data has no associated status, for example, a simple on/off.  
1. "progress" lines have their data shown as a progress bar like the CPU temperature bar.  These bars go after the last system-supplied progress bar and are good when the data has an associated status, for example, when the CPU is too hot its bar turns red.  
1. "button" lines add a button to the page under the last system-supplied button, and are used to initiate an action like turning a dew heater on. 

The fields for each line type are described in the tables below.

The first column lists the name of a field.
The second column lists what type of data the field contains.
The third column describes the field.
The fourth column states whether or not the field _typically_ changes when the data is updated.

| "data" Fields | Field Type        | Meaning | Changes |
| ------------- | ----------- | --------| ----- |
| **type** | text | Must be "data". Describes the type of line this is. | Never. |
| **date/time** | text | The date and time the data was created, in the format: `yyyy-mm-dd hh:mm:ss`. | Yes - every time new data is written to the file. |
| **timeout** | integer | Number of seconds after **date/time** the data should expire.  **0** disables the check. Expired data is silently ignored. | No. |
| **label** | text| The name for this data, for example: "Ambient temperature". | No. |
| **data** | text | The actual data - what should appear in the second column on the web page.  For example, for "Ambient temperature" this might be "20 C". | Yes - every time new data is written to the file. |

&nbsp;

| "progress" Fields | Field Type        | Meaning | Changes |
| ------------- | ----------- | --------| ----- |
| **type** | text | Must be "progress".  Describes the type of line this is. | Never. |
| **date/time** | text | Same as above. | Same as above. |
| **timeout** | integer | Same as above. | Same as above. |
| **label** | text| Same as above. | Same as above. |
| **data** | text | The actual data to appear in the progress bar.  Typically a number followed by an option unit specifier, for example, "20 C" for temperature, but could be any text. | Yes - every time new data is written to the file. |
| **minimum value** | integer | The minimum possible value of **current value**; often 0. | No. |
| **current value** | integer | The current value of the data.  This determines how wide the progress bar is. Will typically be the same as **data** without the unit specifier, for example, "20".  This value should be between **minimum value** and **maximum value** inclusive. | Yes - every time new data is written to the file. |
| **maximum value** | integer | The maximum possible value of **current value**; often 100, especially for percents. | No. |
| **danger** | integer | A **current value** greater than or equal to the **danger** value causes the progress bar to turn red. | No. |
| **warning** | integer | A **current value** less than the **danger** value but greater than or equal to the *warning** value causes the progress bar to turn amber. The progress bar will be green for any value less than **warning**. | No. |
            
&nbsp;

| "button" Fields | Field Type        | Meaning | Changes |
| ------------- | ----------- | --------| ----- |
| **type** | text | Must be "button".  Describes the type of line this is. | Never. |
| **date/time** | text | Same as above. | Same as above. |
| **timeout** | integer | Same as above. | Same as above. |
| **message** | text| An optional status message that should appear near the top of the page after the button is pressed, if the button command was successful.   For example, "Dew heater turned on". If not successful an error message is displayed containing any output from the command. Use "-" to indicate no message. | No. |
| **command** | text | The program that should be executed when the button is pressed.  For example, "/home/pi/turn_on_dew_heater.sh". If needed you can prepend "sudo" to the command. | No. |
| **button class** | text | The button's class, usually used to determine the color of the button.  Common classes are "btn-success" (green), "button-warning" (amber), and "btn-danger" (red). | No. |
| **fa class** | text | The Fonts Awesome class that creates an icon on the button.  For example, the right-facing triangle on the "Start allsky" button has an fa class of "fa-play".  If you don't want an icon on the button, enter "-". | No. |
| **button label** | text | What should appear on the button face, for example, "Enable dew heater". | No. |

## Example
Let's assume you have a weather station that provides the ambient temperature, humidity, and dew point, and the dome over your camera has a dew heater.

You wrote a script called `/home/pi/weather/getWeatherData.sh` that polls the weather station and writes its data to a file called `/home/pi/weather/weatherdata.txt` every minute. You must manually turn the dew heater on and off via a Python script called `/home/pi/dewheater/toggleDewHeater.py` that you obtained from someone else.  (**NOTE**: How to write these scripts is outside the scope of this example.)
That command writes the status of the dew heater to `/home/pi/dewheater/status.txt` whenever you toggle the status.

To get all this working, follow the steps below:

### Determine what data you want to display.
You want to display the temperature, humidity, and dew point, as well as something stating if the dew heater is on or off.  You will use both the humidity percent and dew point to determine if you should turn the dew heater on or off via a toggle button you will add to the web page.

The items to be added to the WebUI's "System" page are thus:
* temperature
* humidity
* dew point
* dew heater on/of
* a button to toggle the dew heater on/off

### Determine what you want to call the items
This is pretty easy.  You will set the **label** fields of the temperature, humidity, dew point, and dew heater on/off to "Ambient temperature", "Humidity", "Dew point", and "Dew heater status" respectively.  You want the temperature and dew point to appear in both Celsius and Fahrenheit, even though the weather station only provides it in Celsius.

The dew heater toggle button will have a **button label** of "Toggle dew heater".

### Determine how you want the data displayed
The temperature and dew point are just numbers with no "good" or "bad" values so you will display them as "data", with the temperature appearing before the dew point.
If the humidity percent gets "too high" you want to call attention to it, so you'll display it as a "progress" bar.
The dew heater toggle switch will be a "button".

### For "progress" bars, determine the **danger** and **warning** cutoffs
You've noticed that when the humidity gets above 90% you get dew on the inside of the dome, so you will set the dew heater **danger** value to 85.  You aren't sure what to use for the **warning** value so you'll initially set it to 75, and will adjust it later if needed.

The other items are of type "data" and "button" so this step doesn't apply to them.

### Determine expiration timeout
If the weather data gets too old it may fool you into turning the dew heater off when it should remain on, so you want its data to expire.  You weather station provides new data every minute.  If it misses a minute or two you don't want the data on the "System" page to disappear, so you will set the temperature and dew point data **timeout** fields to 600 (10 minutes).  Just for fun you will set the humidity **timeout** value to 900 (15 minutes).

The dew heater status information doesn't change unless you manually turn it on or off, so you don't want it's status to expire, hence will use 0 for its **timeout** value.

Timeout values don't really apply to buttons, so you'll set its **timeout** value to 0 as well.

### Determine what button(s) should look like
You like green so will make the dew heater toggle button green by specifying its **button class** as "btn-success".  You want an icon on the button since the other buttons have icons so you go to the [Font Awesome](https://fontawesome.com/v4/icons/) web page to look for an icon (Allsky uses Font Awesome version 4.7).  You pick the "random" icon so will set the button's **fa class** field to "fa-random".

### Modify the `WEBUI_DATA_FILES` variable
You need to enter the names of your data files in the `WEBUI_DATA_FILES` variable of the `config/config.sh` file, but how many data files should you have? You could put all the data in one file with 5 lines (for temperature, humidity, dew point, dew heater status, and button information), but you have two scripts that create files and would need to coordinate between them so they don't overwrite each other.  You pick 2 data files - one with the 3 pieces of weather data since they all come from the same script, and the other with the dew heater status and dew heater button information.

You decide you are going to modify your current scripts to create your current files with the format needed above, so you set
~~~
WEBUI_DATA_FILES="/home/pi/weather/weatherdata.txt:/home/pi/dewheater/status.txt
~~~
Note the the file names must be full path names and must be separated by a colon (":").

### Create/modify scripts to update the data file(s)
Your `/home/pi/weather/getWeatherData.sh` script needs to write the three weather "data" lines and associated fields to `/home/pi/weather/weatherdata.txt` instead of just writing the temperature, humidity, and dew point numbers.
It helps if you have the script create header lines in the output file so you remember what field is what.

Your script would add five lines (two header and three "data" lines) every time it gets new weather data.  Using the decisions you made above, the `/home/pi/weather/weatherdata.txt` would look like the following, assuming it last wrote the data on July 10, 2022 at 7:21 am, the temperature was 20 C, the dew point was 19 C, and the humidity was 87%.  Recall that you wanted the temperature to appear before the dew point on the web page, hence the order below.  Since there is only one progress bar it doesn't matter where in the file you put that line.
~~~
# Type	 Date/Time              timeout Label                   Data
data	 2022-07-10 07:21:00	600	Ambient temperature	20 C (68 F)
data	 2022-07-10 07:21:00	600	Dew point	19 C
# Type	         Date/Time              timeout Label           Data    Min     Current Max     Danger  Warning
progress	 2022-07-10 07:21:00	900	Humidity	87%	0	87	100	85	75
~~~
Note the "data" and "progress" fields are separated by **tabs**.  The header lines (which are ignored since they begin with "#") can be in any format, so you added multiple spaces between columns to line them up with the fields below.

When the weather station provides new data, the `/home/pi/weather/weatherdata.txt` file will be updated with a new **date/time**, new dew point **data**, and new humidity **data* and **current value** values.  The rest of the file will remain the same.

Your `/home/pi/dewheater/status.txt` will look like the following, assume the dew heater is currently off and the dew heater status was last updated at 4:18:03 pm the day before.  Since there is only one "data" and one "button" line, the order doesn't matter.  Note however, that since `/home/pi/dewheater/status.txt` was the second file in the `WEBUI_DATA_FILES` variable, its "data" line will come after the "data" lines in `/home/pi/weather/weatherdata.txt`.  If you wanted it to come first you'd simply reverse the order of the file names in `WEBUI_DATA_FILES`.

~~~
# Type	 Date/Time              timeout Label                   Data
data	 2022-07-09 16:18:03	0	Dew heater status	off
# Type  Date    timeout message command                                 button class    fa class        Button label
button	-	0	-	/home/pi/dewheater/toggleDewHeater.py	btn-success	fa-random	Toggle dew heater
~~~
Notice there is no time specified for the button since it doesn't really make sense, so you entered "-" instead.
Also notice there is no message to display on success.  The web page won't know the status of the dew heater so you don't know if the message should be "Dew heater turned on" or "Dew heater turned off".  Because any output from the **command** is also displayed as a message, you modify the command to return either "Dew heater turned on" or "Dew heater turned off".  Remember that if `toggleDewHeater.py` exits with a failure (i.e., a non-0 exit code) any error message it outputs will be displayed an an error message so you should make sure the error messages are useful.

When you press the "Toggle dew heater" button or call `toggleDewHeater.py` from the command line, it will update the `/home/pi/dewheater/status.txt` file by changing the date/time on the second line, and change "off" to "on".  The rest of the file will remain the same.

**Note**: Commands listed in a button's **command** field must be executable by the web server, which runs as group **www-data**, and must be in a directory that web server has permissions to get to.  Do something like `chmod g+x /home/pi/dewheater/toggleDewHeater.py`.

### Test, test, test.  Then test some more.
To get a feel for what things look like and how the above actually works, create empty `/home/pi/weather/weatherdata.txt` and `/home/pi/dewheater/status.txt` files on your Pi, and copy/paste the file examples above to those files.  Then add
~~~
WEBUI_DATA_FILES="/home/pi/weather/weatherdata.txt:/home/pi/dewheater/status.txt
~~~
to `allsky/config/config.sh`.  Now, go to the "System" page in the WebUI and you should see lines for "Ambient temperature", "Dew point", "Dew heater status", a large red Humidity progress bar, and a green "Toggle dew heater" button at the page.  Refreshing the screen won't change that new information since the data files are not being updated.

Clicking the "Toggle dew heater" button should display a red message at the top that says "'/home/pi/dewheater/toggleDewHeater.py' failed: sh: 1: /home/pi/dewheater/toggleDewHeater.py: not found".  That's the output when the web page tried to execute '/home/pi/dewheater/toggleDewHeater.py' which doesn't exist.

Try making changes to the two data files you created.  For example, change the **command** for the button to "echo Hello, world!".  When you next click on the button you should see a green message the top saying "Hello, world!".  Now change it to "echo Hello, world!; exit 1".  What happens now?  Try changing the date/time to yesterday.  What happens?

After you understand what's happening and why, start modifying your script(s) to put your own data into the required format.

<!-- </details> -->