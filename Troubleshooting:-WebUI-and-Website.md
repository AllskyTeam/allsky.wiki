### This page is for WebUI (`allsky-portal`) and Website (`allsky-website`) troubleshooting tips.

&nbsp;
&nbsp;
***
### After changing the file name you no longer see images on the website
If you change the file name or extension (for example, from "image.jpg" to "myimage.jpg") update the `filename` value in `/var/www/html/allsky/config.js`.  
This also happens if you change the extension, for example, from "image.jpg" to "image.png".

***
### WebUI doesn't accept your username and password (or you forgot what they are)
If you previously changed the username or password they are stored in encrypted format in a file, so delete it, which will restore the default values:
`sudo rm -f /etc/raspap/raspap.auth`


***
### Can't access the WebUI or the website
For example, with the WebUI you aren't prompted for username and password, or the nothing appears when you go to the Website.

This is usually a settings issue.  Look in `/var/log/lighttpd/error.log` for clues to the problem.