### Allsky-website: adjust image size
Adjusting the image size that appears on the allsky-website page is tricky, because the constellation overlay doesn't adjust its size when the image size changes.  To change the image size, change the width and height in `/var/www/html/allsky/virtualsky.json` (or wherever the file is on your server).

If that doesn't help, change the couple occurrences of `max-width: 960px` in the "allsky.css" file.

To change the overlay size, edit `overlaySize` in `/var/www/html/allsky/config.js`.  The size and rotation need to be adjusted manually to match the image size.  This is a trial-and-error effort and may take some time.

**THIS NEEDS TO BE TESTED**