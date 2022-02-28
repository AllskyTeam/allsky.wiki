## WEBUI_DATA_FILES configuration setting
<!-- <details><summary>Click here</summary> -->

The `WEBUI_DATA_FILES` setting in `~/allsky/config/config.sh` allows you to specify a list of file names that contain data to add to the WebUI "System" page.  The data can be anything you want, but often contains weather and/or fan data.

**NOTE: Your `allsky-portal` software must be at version 0.8.3 or later.**

**NOTE: You will need to write (or obtain from somewhere) a script to create a data file in the format specified below.  The instructions below assume you are familiar with writing scripts, which can be in any language you'd like.  The changes needed to implement WEBUI_DATA_FILES are very easy if you are familiar with script writing. **

Each file listed in the `WEBUI_DATA_FILES` variable contains one or more lines.  Blank lines and lines that begin with "#" are ignored.  The remaining lines must contain the fields listed in the tables below, separated by tabs. Each of these lines has its own entry on the "System" page.

There are three types of lines in a data file.  The first word of a line determines what type of line it is:
1. "data" lines specify basic, two-column information that goes before the first progress bar. These lines are good when the data has no associated status, for example, a simple on/off value, like: "Dew heater: on".  
1. "progress" lines display as progress bars like the CPU temperature bar on the "System" page.  Your bars go after the last system-supplied progress bar and are good when the data has an associated status, for example, when the CPU is too hot its bar turns red.  
1. "button" lines add a button to the page under the last system-supplied button, and are used to initiate an action like turning a dew heater on. 

The fields for each line type are described in the tables below.

The first column lists the purpose of the field.
The second column lists the type of data the field contains.
The third column describes the field.
The fourth column states whether or not the field _typically_ changes when the data is updated.

| "data" Fields | Field Type  | Meaning | Changes |
| ------------- | ----------- | --------| ------- |
| **type**      | text        | Must be **data**. Describes the type of line this is. | Never. |
| **timeout**   | integer     | Number of seconds after the data file was created that the data should expire.  **0** disables the check. Expired data is silently ignored. | No. |
| **label**     | text        | The name for this data, for example: "Ambient temperature". | No. |
| **data**      | text        | The actual data - what should appear in the second column on the web page.  For example, for "20 C". | Yes - every time new data is written to the file. |

&nbsp;

| "progress" Fields | Field Type | Meaning | Changes |
| ----------------- | ---------- | --------| ------- |
| **type**          | text       | Must be **progress**.  Describes the type of line this is. | Never. |
| **timeout**       | integer    | Same as above. | Same as above. |
| **label**         | text       | Same as above. | Same as above. |
| **data**          | text       | The actual data to appear in the progress bar.  Typically a number followed by an optional unit specifier, for example, "20 C" for temperature, but could be any text. | Yes - every time new data is written to the file. |
| **minimum value** | integer    | The minimum possible value of **current value**; often 0, but for a temperature will usually be negative. | No. |
| **current value** | integer    | The current value of the data.  This determines how wide the progress bar is. Will typically be the same as **data** without the unit specifier, for example, "20".  This value should be between **minimum value** and **maximum value** inclusive. | Yes - every time new data is written to the file. |
| **maximum value** | integer    | The maximum possible value of **current value**; often 100, especially for percents.  For a temperature, use the highest value you expect the temperature to be. | No. |
| **danger**        | integer    | A **current value** greater than or equal to the **danger** value causes the progress bar to turn red. | No. |
| **warning**       | integer    | A **current value** less than the **danger** value but greater than or equal to the *warning** value causes the progress bar to turn amber. The progress bar will be green for any value less than **warning**. | No. |
            
&nbsp;

| "button" Fields  | Field Type | Meaning | Changes |
| ---------------- | ---------- | --------| ------- |
| **type**         | text       | Must be **button**.  Describes the type of line this is. | Never. |
| **message**      | text       | An optional status message that should appear near the top of the page after the button is pressed, if the button command was successful.   For example, "Dew heater turned on". If not successful an error message is displayed containing any output from the command. Use "-" to indicate no message. | No. |
| **command**      | text       | The program that should be executed when the button is pressed.  For example, "/home/pi/turn_on_dew_heater.sh". If needed you can prepend "sudo" to the command. | No. |
| **button color** | text       | The button's color.  Choices are: red, green, blue, amber, white, or black.  If you want a different color you'll need to add it to the end of `/var/www/html/dist/css/custom.css`. | No. |
| **FA icon**     | text       | The Fonts Awesome (FA) icon on the button.  For example, the right-facing triangle on the "Start allsky" button has an FA icon of "fa-play".  If you don't want an icon on the button, enter "-". | No. |
| **button label** | text       | What should appear on the button face, for example, "Enable dew heater". | No. |

## Example
Let's assume you have a weather station that provides the ambient temperature, humidity, and dew point, and the dome over your camera has a dew heater.

You wrote a script called `/home/pi/weather/getWeatherData.sh` that polls the weather station and writes its data to a file called `/home/pi/weather/weatherdata.txt` every minute. You must manually turn the dew heater on and off via a Python script called `/home/pi/dewheater/toggleDewHeater.py` that you obtained from someone else.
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
This is pretty easy.  You will set the **label** fields of the temperature, humidity, dew point, and dew heater on/off to "Ambient temperature", "Humidity", "Dew point", and "Dew heater status" respectively.  You want the temperature to appear in both Celsius and Fahrenheit, even though the weather station only provides it in Celsius.

The dew heater toggle button will have a **button label** of "Toggle dew heater".

### Determine how you want the data displayed
The temperature is just a number with no "good" or "bad" values so you will display it as "data".
Although the dew point is also just a number, you want to highlight when it's getting close to the temperature so you'll know it's possible for dew to form.  Hence, you'll display it as a "progress" bar, and want it directly below the temperature, so it will be the first "progress" entry.
If the humidity percent gets "too high" you want to call attention to it, so you'll display it as the second "progress" bar.
The dew heater toggle switch will be a "button".

### For "progress" bars, determine the **danger** and **warning** cutoffs
You've noticed that when the humidity gets above 90% you get dew on the inside of the dome, so you will set the dew heater **danger** value to 85.  You aren't sure what to use for the **warning** value so you'll initially set it to 75, and will adjust it later if needed.

The cutoffs for the dew point will vary based on the temperature so will require some logic in `/home/pi/weather/getWeatherData.sh`.  Let's say you decide to set the **danger** cutoff to be 90% of the temperature, and the **warning** cutoff to be 80%.  For example, if the temperature is 20 C, the dew point **danger** cutoff would be 18 C (20 * 0.9) and the **warning** cutoff would be 16 C (20 * 0.8).  The `/home/pi/weather/getWeatherData.sh` program needs to recalculate those cutoffs every time it obtains new data.

The other items are of type "data" and "button" so this step doesn't apply to them.

### Determine expiration timeout
If the weather data gets too old it may fool you into turning the dew heater off when it should remain on, so you want its data to expire.  You weather station provides new data every minute.  If it misses a minute or two you don't want the data on the "System" page to disappear, so you will set the temperature and dew point data **timeout** fields to 600 (10 minutes).  Just for fun you will set the humidity **timeout** value to 900 (15 minutes).

The dew heater status information doesn't change unless you manually turn it on or off, so you don't want it's status to expire, hence will use 0 for its **timeout** value.

Timeout values don't apply to buttons.

### Determine what button(s) should look like
You like green so will make the dew heater toggle button green by specifying its **button color** as "green".  You want an icon on the button since the other buttons have icons so you go to the [Font Awesome](https://fontawesome.com/v4/icons/) web page to look for an icon (Allsky uses Font Awesome version 4.7).  You pick the "random" icon so will set the button's **FA icon** field to "fa-random" (don't forget to add the leading "fa-").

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

Your script would add five lines (two header and three "data" lines) every time it gets new weather data.  Using the decisions you made above, the `/home/pi/weather/weatherdata.txt` would look like the following, assuming the temperature was 20 C, the dew point was 19 C, and the humidity was 87%.  Recall that you wanted the dew point to appear before the humidity on the web page, hence the order below.  Since there is only one "data" line it doesn't matter where in the file you put that line.
~~~
# Type	 timeout Label                   Data
data	 600	Ambient temperature	20 C (68 F)
# Type	         timeout Label          Data    Min     Current Max     Danger  Warning
progress	 600	Dew point	19 C	-50	19	100	18	16
progress	 900	Humidity	87%	0	87	100	85	75
~~~
Note the "data" and "progress" fields are separated by **tabs**.  The header lines (which are ignored since they begin with "#") can be in any format, so to make it easier to ensure you have the correct fields you added multiple spaces between columns to line them up with the fields below.

When the weather station provides new data, the `/home/pi/weather/weatherdata.txt` file will be updated with new **data** for the Ambient temperature, new **data**, **current**, **danger**, and **warning** values for Dew point, and new **data** and **current value** values for Humidity.  The rest of the file will remain the same.

Your `/home/pi/dewheater/status.txt` will look like the following, assuming the dew heater is currently off.  Since there is only one "data" and one "button" line, the order doesn't matter.  Note however, that since `/home/pi/dewheater/status.txt` was the second file in the `WEBUI_DATA_FILES` variable, its "data" line will come after the "data" lines in `/home/pi/weather/weatherdata.txt`.  If you wanted it to come first you'd simply reverse the order of the file names in `WEBUI_DATA_FILES`.

~~~
# Type	 Timeout Label                  Data
data	 0	Dew heater status	off
# Type  message command                                 Color   FA icon         Button label
button	-	/home/pi/dewheater/toggleDewHeater.py	green	fa-random	Toggle dew heater
~~~
Notice the **message* field has a "-" which means there's no message to display on success.  This is because the `toggleDewHeater.py` command outputs "Dew heater turned on" or "Dew heater turned off", and that output is displayed as a message.  Remember that if `toggleDewHeater.py` exits with a failure (i.e., a non-0 exit code) any error message it outputs will be displayed as an error message on the web page so you should make sure those error messages are useful.

When you press the "Toggle dew heater" button or call `toggleDewHeater.py` from the command line, it will update the `/home/pi/dewheater/status.txt` file by changing the "off" to "on".  The rest of the file will remain the same.

**Note**: Commands listed in a button's **command** field must be executable by the web server running as group **www-data**, and must be in a directory that web server has permissions to get to.  Do something like `chmod g+x /home/pi/dewheater/toggleDewHeater.py`.

### Test, test, test.  Then test some more.
To get a feel for what things look like and how the above actually works, create empty `/home/pi/weather/weatherdata.txt` and `/home/pi/dewheater/status.txt` files on your Pi, and copy/paste the file examples above to those files.  Then add
~~~
WEBUI_DATA_FILES="/home/pi/weather/weatherdata.txt:/home/pi/dewheater/status.txt
~~~
to `allsky/config/config.sh`.  Now, go to the "System" page in the WebUI and you should see lines for "Ambient temperature", "Dew heater status", a large red Humidity progress bar, and a green "Toggle dew heater" button at the page.  Refreshing the screen won't change that new information since the data files are not being updated.

Clicking the "Toggle dew heater" button should display a red message at the top of the web page that says "'/home/pi/dewheater/toggleDewHeater.py' failed: sh: 1: /home/pi/dewheater/toggleDewHeater.py: not found".  That's the output when the web page tried to execute '/home/pi/dewheater/toggleDewHeater.py' which doesn't exist.

Try making changes to the two data files you created.  For example, change the **command** for the button to "echo Hello, world!".  When you next click on the button you should see a green message the top saying "Hello, world!".  Now change it to "echo Hello, world!; exit 1".  What happens now?

After you understand what's happening and why, start modifying your script(s) to put your own data into the required format.

### Troubleshooting
If you get a message about the first field needing to be "data", "progress", or "button" but those words ARE at the beginning of a line, the fields probably aren't separated by tabs.  If you get a message saying you don't have the correct number of fields, count them to verify, and make sure the fields are separated by tabs, not spaces.

<!-- </details> -->