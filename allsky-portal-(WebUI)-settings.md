## WEBUI_DATA_FILES configuration setting
<!-- <details><summary>Click here</summary> -->

The `WEBUI_DATA_FILES` setting in `~/allsky/config/config.sh` allows you to specify a colon-separated list of file names that contain data to add to the WebUI "System" page.  The data can be anything you want, but often contains weather and dome data.

Each file listed in the `WEBUI_DATA_FILES` variable contains one or more lines and each line has its own entry on the "System" page.  Blank lines and lines that begin with "#" are ignored.  Each data line must contain the fields listing in the tables below, separated by tabs.

There are three types of lines in the data files.  The first word of each line determine what type of line it is:
1. "data" lines specify basic, two-column information that goes before the first progress bar. These lines are good when the data has no associated status, for example, a simple on/off.  
1. "progress" lines cause their data to be shown as a progress bar like the CPU temperature bar.  These bars go after the last system-supplied progress bar and are good when the data has an associated status, for example, when the CPU is too hot its bar turns red.  
1. "button" lines cause a button to be added to the page under the last system-supplied button, and are used to initiate some action like turning a dew heater on. 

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
| **message** | text| A status message that should appear near the top of the page after the button is pressed, if the button action was successful.   For example, "Dew heater turned on". If not successful an error message is displayed containing any output from the command. | No. |
| **action** | text | The program that should be executed when the button is pressed.  For example, "/home/pi/turn_on_dew_heater.sh". If needed you can prepend "sudo" to the command. | No. |
| **button class** | text | The button's class, usually used to determine the color of the button.  Common classes are "btn-success" (green), "button-warning" (amber), and "btn-danger" (red). | No. |
| **fa class** | text | The Fonts Awesome class that creates an icon on the button.  For example, the right-facing triangle on the "Start allsky" button has an fa class of "fa-play".  If you don't want an icon on the button, enter "-". | No. |
| **button label** | text | What should appear on the button face, for example, "Enable dew heater". | No. |

## Example
Let's assume you have a weather station that provides the ambient temperature, humidity, and dew point, and the dome over your camera has a dew heater.

You wrote a script called `/home/pi/weather/getWeatherData.sh` that polls the weather station and writes its data to a file called `/home/pi/weather/weatherdata.txt` every minute. You must manually turn the dew heater on and off via a command called `/home/pi/dewheater/toggleDewHeater.py` (a Python script) that you obtained from someone else.  (**NOTE**: How to write these scripts is outside the scope of this example.)
That command writes the status of the dew heater to `/home/pi/dewheater/status.txt` whenever you toggle the status.

To get all this working, follow the steps below:

1. ### Determine what data you want to display.
You want to display the temperature, humidity, and dew point, as well as something stating if the dew heater is on or off.  You will use both the humidity percent and dew point to determine if you should turn the dew heater on or off via a toggle button you will add to the web page.

The items to be added to the WebUI's "System" page are thus:
* temperature
* humidity
* dew point
* dew heater on/of
* a button to toggle the dew heater on/off

1. ### Determine what you want to call the items
This is pretty easy.  You will set the **label** fields of the temperature, humidity, dew point, and dew heater on/off to "Ambient temperature", "Humidity", "Dew point", and "Dew heater status" respectively.  You want the temperature and dew point to appear in both Celsius and Fahrenheit, even though the weather station only provides it in Celsius.

The dew heater toggle button will have a **button label** of "Toggle dew heater".

1. ### Determine how you want the data displayed
The temperature and dew point are just numbers with no "good" or "bad" values so you will display them as "data", with the temperature appearing before the dew point.
If the humidity percent gets "too high" you want to call attention to it, so you'll display it as a "progress" bar.
The dew heater toggle switch will be a "button".

1. ### For "progress" bars, determine the **danger** and **warning** cutoffs
You've noticed that when the humidity gets above 90% you get dew on the inside of the dome, so you will set the dew heater **danger** value to 85.  You aren't sure what to use for the **warning** value so you'll initially set it to 75, and will adjust it later if needed.

The other items are of type "data" and "button" so this step doesn't apply to them.

1. ### Determine expiration timeout
If the weather data gets too old it may fool you into turning the dew heater off when it should remain on, so you want its data to expire.  You weather station provides new data every minute.  If it misses a minute or two you don't want the data on the "System" page to disappear, so you will set the weather data **timeout** fields to 600 (10 minutes).

The dew heater status information doesn't change unless you manually turn it on or off, so you don't want it's status to expire, hence will use 0 for its **timeout** value.

Timeout values don't really apply to buttons, so you'll set its **timeout** value to 0 as well.

1. ### If you want a button, what should it look like
You like green so will make the dew heater toggle button green by specifying its **button class** as "btn-success".  You want an icon on the button so you go to the [Font Awesome](https://fontawesome.com/v4/icons/) web page to look for an icon you like (Allsky uses Font Awesome version 4.7).  You pick the "random" icon so will set the button's **fa class** field to "fa-random".

1. ### Modify the `WEBUI_DATA_FILES` variable
You need to enter the names of your data files in the `WEBUI_DATA_FILES` variable of the config/config.sh file, but how many data files should you have? You could put all the data in one file with 5 lines (for temperature, humidity, dew point, dew heater status, and button information, but you have two scripts that create files and would need to coordinate between them so they don't overwrite each other.  You pick 2 data files - one with the 3 pieces of weather data since they all come from the same script, and the other with the dew heater status and button information.

You decide you are going to modify your current scripts to create your current files with the format needed above, so you set
~~~
WEBUI_DATA_FILES="/home/pi/weather/weatherdata.txt:/home/pi/dewheater/status.txt
~~~
Note the the file names must be full path names and must be separated by a colon (":").

1 ### Create/modify scripts to update the data files
Your `/home/pi/weather/getWeatherData.sh` script needs to write the "data" fields to `/home/pi/weather/weatherdata.txt` instead of just writing the temperature, humidity, and dew point numbers.
It helps if you have your script create a header line that looks like
~~~
# Type	 Date/Time	timeout_s	Label	Data	Min	Current	Max	Danger	Warning
~~~
so you remember what field is what.  Note the fields are separated by tabs.
Your script would add three lines every 

1. ### Test.

<!-- </details> -->