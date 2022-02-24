
## After changing the file name in the WebUI you no longer see images on the website
If you change the file name or extension (for example, from "**image**.jpg" to "**myimage**.jpg" or from "image.***jpg**" to "image.**png**")
you must update the `fileName` value in `/var/www/html/allsky/config.js`.
***


## Can't access the Website from a browser
If nothing appears when you go to the Website it's usually a settings issue.  Look in `/var/log/lighttpd/error.log` for clues to the problem.

If you are using the Pi's hostname in the URL, for example `http://allsky/allsky`, then try using the Pi's IP address,
for example `http://192.168.0.21/allsky`.

***
## Archived video files have no thumbnail
If you click on the "Archived Timelapses" icon on the left side of the website and all the videos say "No Thumbnail", see below.

### On your Pi
This shouldn't happen on the Pi - it should automatically create the thumbnails when you go to the archived timelapses directory.
Look in `/var/log/lighttpd/error.log` for clues to the problem.

### On a remote server
The Website calls the PHP `exec()` function which in turns calls the `ffmpeg` command to create the thumbnails.
Many hosting solutions disable the `exec()` function for security reasons, so the `ffmpeg` command cannot run and create the thumbnails.

A future version of Allsky will allow the option of creating the thumbnails on the Pi and uploading to the website; in the meantime, you are out of luck.

If you control the remote server, check that the `exec()` functions works and the `ffmpeg` command exists.  Older versions of `ffmpeg` don't support the H264 Decoder used to create the thumbnails so you may need to update `ffmpeg`.