### This page is for WebUI (`allsky-portal`) and Website (`allsky-website`) troubleshooting tips.


***
### After changing the file name you no longer see images on the website
If you change the file name or extension (for example, from "image.jpg" to "myimage.jpg") update the `filename` value in `/var/www/html/allsky/config.js`.  
This also happens if you change the extension, for example, from "image.jpg" to "image.png".

*
***
### Can't access the WebUI or the website
This is usually a settings issue.  Look in `/var/log/lighttpd/error.log` for clues to the problem.

If the WebUI doesn't accept your username and password,