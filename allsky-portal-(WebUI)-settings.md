## WEBUI_DATA_FILES configuration setting
<!-- <details><summary>Click here</summary> -->

The `WEBUI_DATA_FILES` setting in `~/allsky/config/config.sh` allows you to specify a list of file names that contain information and buttons to add to the WebUI "System" page.  The data can be anything you want, but often contains weather and/or fan data.

> **NOTE: Your `allsky-portal` software must be at version 0.8.3 or later.**

> **NOTE: You need to provide script(s) to create file(s) in the format specified below.**
This tutorial assumes you are familiar with writing scripts; if so, the changes needed to implement WEBUI_DATA_FILES are very easy, despite the length of this tutorial.

Each file listed in the `WEBUI_DATA_FILES` variable contains one or more lines.  Blank lines and lines that begin with "#" are ignored.  The remaining lines must contain the fields listed in the tables below, separated by tabs. Each of these lines has its own entry on the "System" page.

There are three types of lines in a data file.  The first word of a line determines what type of line it is:
1. "data" lines specify basic, two-column information that goes before the first progress bar. These lines are good when the data has no associated status, for example, a simple on/off value, like: "Dew heater: &nbsp; &nbsp; on".  
1. "progress" lines display as progress bars like the CPU temperature bar on the "System" page.  Your bars go after the last system-supplied progress bar and are good when the data has an associated status, for example, when the CPU is too hot its bar turns red.  
1. "button" lines add a button to the page under the last system-supplied button, and are used to initiate an action like turning a dew heater on. 

The fields for each line type are described in the tables below.
The first column lists the purpose of the field.
The second column lists the type of data the field contains.
The third column describes the field.
The fourth column states whether or not the field _typically_ changes when the data is updated.

| "data" Fields | Field Type  | Description | Typically Changes |
| ------------- | ----------- | ------------| ----------------- |
| **type**      | text        | Must be **data**. Defines the line type. | Never. |
| **timeout**   | integer     | Number of seconds after the data file was created that the data should expire.  **0** disables the check. Expired data is displayed in red with "(EXPIRED)" appended to the label. | No. |
| **label**     | text        | The name for this data, for example: "Ambient temperature". | No. |
| **data**      | text        | The actual data - what should appear in the second column on the web page.  For example, for "20 C". | Yes - every time new data is written to the file. |

&nbsp;

| "progress" Fields | Field Type | Description | Typically Changes |
| ----------------- | ---------- | ----------- | ----------------- |
| **type**          | text       | Must be **progress**. | Never. |
| **timeout**       | integer    | Number of seconds after the data file was created that the data should expire.  **0** disables the check. Expired data is displayed in red with "(EXPIRED)" appended to the label. | No. |
| **label**         | text       | The name for this data, for example: "Dew point". | No. |
| **data**          | text       | The actual data to appear in the progress bar.  Typically a number followed by an optional unit specifier, for example, "20 C" for temperature, but could be any text. | Yes - every time new data is written to the file. |
| **minimum value** | integer    | The minimum possible value of **current value**; often 0, but for a temperature will usually be negative. | No. |
| **current value** | integer    | The current value of the data.  This determines how wide the progress bar is. Will typically be the same as **data** without the unit specifier, for example, "20".  This value should be between **minimum value** and **maximum value** inclusive. | Yes - every time new data is written to the file. |
| **maximum value** | integer    | The maximum possible value of **current value**; often 100, especially for percents.  For a temperature, use the highest value you expect the temperature to be. | No. |
| **danger**        | integer    | A **current value** greater than or equal to the **danger** value causes the progress bar to turn red. | No. |
| **warning**       | integer    | A **current value** greater than or equal to the **warning** value and less than the **danger** value causes the progress bar to turn amber. The progress bar will be green for any value less than **warning**. | No. |
            
&nbsp;

| "button" Fields  | Field Type | Description | Typically Changes |
| ---------------- | ---------- | ----------- | ----------------- |
| **type**         | text       | Must be **button**. | Never. |
| **message**      | text       | An optional status message that should appear near the top of the page after the button is pressed and the button command was successful.   For example, "Dew heater turned on". If not successful an error message is displayed containing any output from the command. Use "-" to indicate no message should be displayed on success (error messages will still be displayed). | No. |
| **command**      | text       | The program that should be executed when the button is pressed.  For example, "/home/pi/turn_on_dew_heater.sh". If needed you can prepend "sudo" to the command. | No. |
| **button color** | text       | The button's color.  Choices are: red, green, blue, yellow, cyan, white, and black.  If you want a different color add it to the end of `/var/www/html/dist/css/custom.css`. | No. |
| **FA icon**     | text       | The Fonts Awesome (FA) icon on the button.  For example, the right-facing triangle on the "Start allsky" button has an FA icon of "play".  If you don't want an icon on the button, enter "-". | No. |
| **button label** | text       | What should appear on the button face, for example, "Enable dew heater". | No. |

## Example
Let's assume you have a weather station that provides the ambient temperature, humidity, and dew point, and the dome over your camera has a dew heater.

You wrote a script called `/home/pi/weather/getWeatherData.sh` that polls the weather station and writes the ambient temperature, humidity, and dew point to a file called `/home/pi/weather/weatherdata.txt` every minute. You must manually turn the dew heater on and off via a Python script called `/home/pi/dewheater/toggleDewHeater.py`.
The `toggleDewHeater.ph` command toggles the status of the dew heater and writes the new status (either "on" or "off") to `/home/pi/dewheater/status.txt` whenever you call the program.

To get all this working, follow the steps below:

### Determine what data you want to display.
You want to display the temperature, humidity, dew point, and dew heater status.  You will use both the humidity and dew point numbers to determine if you should turn the dew heater on or off via a toggle button you will add to the web page.  You want the temperature in Celsius and Fahrenheit.

You will add the following to the WebUI's "System" page:
* temperature
* humidity
* dew point
* dew heater status
* a button to toggle the dew heater on/off

### Determine what you want to call the items
This is pretty easy.  You will set the **label** fields for the temperature, humidity, dew point, and dew heater status to "Ambient temperature", "Humidity", "Dew point", and "Dew heater status" respectively.  The dew heater toggle button will have a **button label** of "Toggle dew heater".

### Determine how you want the data displayed
The temperature is just a number with no "good" or "bad" value so you will display it as "data".

Although the dew point is also just a number, you want to highlight it when it's getting close to the ambient temperature so you'll know it's possible for dew to form.  Hence, you'll display it as a "progress" bar.

If the humidity gets too high you want to call attention to it, so you'll display it as a "progress" bar.

The dew heater toggle switch will be a "button".

### For "progress" bars, determine the "danger" and "warning" cutoffs and "minimum value" and "maximum value"
You've noticed that when the humidity gets above 90% you get dew on the inside of the dome, so you will set the dew heater **danger** value to 85.  You aren't sure what to use for the **warning** value so you'll initially set it to 75, and will adjust it later if needed.  
By definition humidity ranges from 0% to 100% so use 0 and 100 for its **minimum value** and **maximum value** respectively.

The cutoffs for the dew point will vary based on the temperature so will require some logic in `getWeatherData.sh`.  Let's say you decide to set the dew point **danger** cutoff to be 90% _of the ambient temperature_, and the **warning** cutoff to be 80%.  This means if the ambient temperature is 20 C, the dew point **danger** cutoff would be 18 C (20 * 0.9) and the **warning** cutoff would be 16 C (20 * 0.8).  The `getWeatherData.sh` program needs to recalculate those cutoffs every time it obtains new data.  
You aren't interested in dew point values significantly less than the ambient temperature since the chance of dew in those cases is almost zero, so you'll set the dew point **minimum value** to the ambient temperature minus 5 degrees.
Likewise, you aren't interested in dew point values significantly greater than the ambient temperature since it's almost certain there will be dew, so you'll set the **maximum value** to the dew point **danger** value plus 3 degrees.  This in effect sets the left side of the progress bar to be (ambient - 5) and the right side of the bar to be (**danger** + 3).


The other items are of type "data" and "button" so this step doesn't apply to them.

### Determine expiration timeout
If the weather data gets too old it may fool you into turning the dew heater off when it should remain on, so you want its data to expire.  Your weather station provides new data every minute.  If it misses a minute or two you don't want the data on the "System" page to turn red, so you will set the temperature and dew point data **timeout** fields to 600 (10 minutes).  Just for fun you will set the humidity **timeout** value to 900 (15 minutes).

The dew heater status information doesn't change unless you manually turn it on or off, so you don't want it's status to expire, hence will use 0 for its **timeout** value.

Timeout values don't apply to buttons.

### Determine what button(s) should look like
You like green so will make the dew heater toggle button green by specifying its **button color** as "green".

You want an icon on the button since the other buttons have icons, so you go to the [Font Awesome](https://fontawesome.com/v4/icons/) web page to look for an icon (Allsky uses Font Awesome version 4.7).  You pick the "random" icon so will set the button's **FA icon** field to "random".

### Modify the `WEBUI_DATA_FILES` variable
You need to enter the names of your files in the `WEBUI_DATA_FILES` variable of the `config/config.sh` file, but how many files should you have? You could put everything in one file but you have two scripts that create files and would need to coordinate between them so they don't overwrite each other.  You decide on three data files - one with the weather data, one with the dew heater status, and one with the dew heater button information.  You could have put the button information in the first or second file, but to simplify the `toggleDewHeater.ph` script you put it in a 3rd file that will never change.  You call the 3rd file `/home/pi/dewheater/button.txt`. 

This is what you use:
~~~
WEBUI_DATA_FILES="/home/pi/weather/weatherdata.txt:/home/pi/dewheater/status.txt:/home/pi/dewheater/button.txt
~~~
**Note**: the file names must be full path names and must be separated by colons (":").

The "data", "progress", and "button" lines in the first file will come first on the "System" page; those in the second file will come second on the "System" page, etc.  You can change the order items appear on the "System" page by changing the order of files in the `WEBUI_DATA_FILES` variable.

### Create/modify scripts to update the data file(s)
The `getWeatherData.sh` script needs to write the three weather "data" lines to `/home/pi/weather/weatherdata.txt`.
It helps if you have the script create header lines in the output file so you remember what field is what.

The program's logic would be:
1. Get the data from the hardware.
1. Optionally write the "data" header line to `/home/pi/weather/weatherdata.txt`.
1. Calculate the Fahrenheit ambient and dew point temperatures based on the Celsius value returned by the hardware. 
1. Append the Ambient temperature "data" line to the file.
1. Optionally append the "progress" header line to the file.
1. Calculate new **danger** and **warning** values for the Dew point.
1. Append the Dew point "progress" line to the file.
1. Append the Humidity "progress" line to the file.
1. Wait for the next update from the hardware, then go back to step 1.

Using the decisions you made above, the `/home/pi/weather/weatherdata.txt` would look like the following, assuming the temperature was 20 C, the dew point was 17 C, and the humidity was 87%.
~~~
# Type	 timeout Label                  Data
data	 600	Ambient temperature	20 C (68 F)

# Type	        timeout Label           Data    Min     Current Max     Danger  Warning
progress	600	Dew point	17 C (63 F)	-13	17	47	18	16
progress	900	Humidity	87%	0	87	100	85	75
~~~
Note all fields are separated by **tabs**.  The header lines (which are ignored since they begin with "#") can be in any format, so to make it easier to ensure you have the correct fields you added multiple spaces between their columns to more-or-less line them up with the data fields below.

When the weather station provides new data, the `/home/pi/weather/weatherdata.txt` file will be updated with a new **data** value for the Ambient temperature, new **data**, **current value**, **danger**, and **warning** values for Dew point, and new **data** and **current value** values for Humidity.  The rest of the file will remain the same.

The `toggleDewHeater.py` program needs to write the dew heater status "data" line to `/home/pi/dewheater/status.txt` every time it is executed.
Its logic is:
1. Get the dew heater status from the hardware.
1. Toggle the status.
1. Optionally write the "data" header line to `/home/pi/dewheater/status.txt`.
1. Append the new dew heater status "data" line to the file.
1. Output "Dew heater turned on" or "Dew heater turned off".
1. Exit.

The `/home/pi/dewheater/status.txt` file will look like the following after clicking the button, assuming the dew heater is currently off.

~~~
# Type	 Timeout Label                  Data
data	 0	Dew heater status	on
~~~

Since the toggle button won't change, create the `/home/pi/dewheater/button.txt` file manually:
~~~
# Type  message command                                 Color   FA icon Button label
button	-	/home/pi/dewheater/toggleDewHeater.py	green	random	Toggle dew heater
~~~
Notice the **message** field is "-" which means there's no message to display on success.  This is because the `toggleDewHeater.py` command outputs "Dew heater turned on" or "Dew heater turned off", and that output is displayed as a message.  Remember that if `toggleDewHeater.py` exits with a failure (i.e., a non-0 exit code) any error message it outputs will be displayed as an error message on the web page so you should make sure those error messages are useful.

When you press the "Toggle dew heater" button or call `toggleDewHeater.py` from the command line, it will update the `/home/pi/dewheater/status.txt` file by changing the "off" to "on" or vice versa.  The rest of the file remains the same.

**Note**: Commands listed in a button's **command** field must be executable by the web server running as group **www-data**, and must be in a directory that web server has permissions to get to.  `chmod g+x /home/pi/dewheater/toggleDewHeater.py` will fix permissions on the command.


### Test, test, test.  Then test some more.
To get a feel for what things look like and how the above actually works, copy/paste the above file examples to `/home/pi/weather/weatherdata.txt`, `/home/pi/dewheater/status.txt`, and `/home/pi/dewheater/button.txt` files on your Pi.  Then add
~~~
WEBUI_DATA_FILES="/home/pi/weather/weatherdata.txt:/home/pi/dewheater/status.txt
~~~
to `allsky/config/config.sh`.  Now, go to the "System" page in the WebUI and in addition to the normal information you should see the items you added.  Refreshing the screen won't change those items since the data files are not being updated yet.

Clicking the "Toggle dew heater" button should display a red message at the top of the web page that says "'/home/pi/dewheater/toggleDewHeater.py' failed: sh: 1: /home/pi/dewheater/toggleDewHeater.py: not found".  That's the output when the web page tried to execute '/home/pi/dewheater/toggleDewHeater.py' which doesn't exist.

Try making changes to the three files you created.  For example, change the **command** for the button to "echo Hello, world!".  When you next click on the button you should see a green message at the top saying "Hello, world!".  Now change it to "echo Hello, world!; exit 1".  What happens now?

After you understand what's happening and why, start modifying your script(s) to put your own data into the required format.

### Tips
To see what the button colors look like, add the following lines to `/home/pi/dewheater/button.txt`:
~~~
button	-	/home/pi/dewheater/toggleDewHeater.py	red	random	red
button	-	/home/pi/dewheater/toggleDewHeater.py	green	random	green
button	-	/home/pi/dewheater/toggleDewHeater.py	blue	random	blue
button	-	/home/pi/dewheater/toggleDewHeater.py	yellow	random	yellow
button	-	/home/pi/dewheater/toggleDewHeater.py	cyan	random	cyan
button	-	/home/pi/dewheater/toggleDewHeater.py	white	random	white
button	-	/home/pi/dewheater/toggleDewHeater.py	black	random	black
~~~

### Troubleshooting
If you get a message about the first field needing to be "data", "progress", or "button" but those words ARE at the beginning of a line, the fields probably aren't separated by tabs.  If you get a message saying you don't have the correct number of fields, count them to verify, and make sure the fields are separated by tabs, not spaces.

<!-- </details> -->