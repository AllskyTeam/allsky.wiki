* If you want to install the AllSky Software somewhere other than `/home/pi/allsky`, for example, in `/home/xyz`, do the following:

`mkdir /home/xyz`    # if it's not already there.

`cd /home/xyz`

`sudo apt-get install git`

`git clone --recursive https://github.com/thomasjacquin/allsky.git`

`cd allsky`

**NEED TO EDIT ALLSKY_HOME** - where is it at this point?
 
`./install.sh`