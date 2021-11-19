**This page contains miscellaneous tips that don't neatly fall into one of the other pages.**
***

### Focusing
<details><summary>Click here</summary>

Try get your camera at least roughly focused during the day. It'll be easier to see your focus ring, and exposure duration will be much shorter. (#580)
***
</details>


### Allsky-website: adjust image size
<details><summary>Click here</summary>

Adjusting the image size that appears on the allsky-website page is tricky, because the constellation overlay doesn't adjust its size when the image size changes.  To change the image size, change the width and height in `/var/www/html/allsky/virtualsky.json` (or wherever the file is on your server).

If that doesn't help, change the couple occurrences of `max-width: 960px` in the "allsky.css" file.

To change the overlay size, edit `overlaySize` in `/var/www/html/allsky/config.js`.  The size and rotation need to be adjusted manually to match the image size.  This is a trial-and-error effort and may take some time.

**THIS NEEDS TO BE TESTED**

***
</details>

### Pro-tip: install the `gh` cli tool on your allsky machine, so you can easily collaborate using Github Gists
<details><summary>Click here</summary>

Click [here](https://cli.github.com/) for the full details or download the latest release from [here](https://github.com/cli/cli/releases/latest). Once you have the cli installed, you can easily upload a script you wrote with something like:

* `gh gist create -d "a tool to find alien spaceships" < my_awesome_allsky_script.py`

or share logs using something like
* `journalctl --since 05:00 -u allsky | gh gist create`
* `gh gist create < log.txt`

***
</details>