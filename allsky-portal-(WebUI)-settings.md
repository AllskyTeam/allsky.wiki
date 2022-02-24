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
| **minimum value** | integer | The minimum possible value; often 0. | No. |
| **current value** | integer | The current value.  This determines how wide the progress bar is. Will typically be the same as **data** without the unit specifier, for example, "20".  This value should be between "minimum value" and "maximum value" inclusive. |
| **maximum value** | integer | The maximum possible value; often 100. |
| **danger** | integer | A "current value" greater than or equal to "danger" causes the progress bar to turn red.
| **warning** | integer | A "current value" less than "danger" but greater than or equal to "warning" causes the progress bar to turn amber. Any value below "warning" causes the progress bar to be green. |

&nbsp;

| "button" Fields | Field Type        | Meaning | Changes |
| ------------- | ----------- | --------| ----- |
| **type** | text | Either "data", "progress", or "button".  Describes the type of line this is. | No. |
| **date/time** | text | Same as above. | Same as above. |
| **timeout** | integer | Same as above. | Same as above. 
| **message** | text| A message that should appear when the button is pressed.  For example, "Turning on dew heater". |
| **action** | text | The program that should be executed when the button is pressed.  For example, "/home/pi/turn_on_dew_heater.sh". |
| **button class** | text | The button's class, usually used to determine the color of the button.  Common classes are "btn-success" (green), "button-warning" (amber), and "btn-danger" (red). |
| **fa class** | text | The Fonts Awesome class that creates an icon on the button.  For example, the right-facing triangle on the "Start allsky" button has an fa class of "fa-play". |
| **button label** | text | What should appear on the button face, for example, "Enable dew heater". |

<!-- </details> -->