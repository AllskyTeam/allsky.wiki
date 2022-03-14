### How to clean up Allsky files from your web site.
This assumes your startrails, keograms, and timelapse videos are stored in the directories specified in `ftp-settings.sh`.

The instructions below can be used to remove old images from a website on your Pi, or a remote website.

Because remote web sites vary, the instructions below are generic and it's assumed you know how to perform the steps.

* If the website is on your Pi:  
  `cd /var/www/html/allsky`.  If the website is remote, connect to the web site.
* For each of the `startrails`, `keograms`, and `videos` directories do the following:
  * Enter that directory.
  * Search for all *.jpg, *.png, or *.mp4 files older than your threshold, for example, older than one month.
  * Remove them.  Do NOT remove the `index.php` files!
  * Enter the `thumbnails` sub-directory and delete files older than your threshold.

In the future we plan to support automatic cleanup of websites on your Pi, similar to how the `AUTO_DELETE` and `NIGHTS_TO_KEEP` settings clean up `~/allsky/images`.