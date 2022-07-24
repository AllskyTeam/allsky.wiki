# Uploads using FTP/SFTP fail
The most common causes of FTP/SFTP failures are:


### Incorrect settings
<details><summary>Click Here</summary>
&nbsp; 

> Most people use "ftp" or "sftp", so this section will assume that.  The term "remote website" means a website not on your Pi, but on a remote server, possibly one you pay for services on.

The `REMOTE_HOST`, `REMOTE_USER`, and `REMOTE_PASSWORD` settings in `ftp-settings.sh` must be correct. If you can't login to your remote server with that information, Allsky won't be able to either.  Single quotes in the password can cause a problem for Allsky.

The values you entered into `ftp-settings.sh` like `IMAGE_DIR` and `KEOGRAM_DIR` must match the directory structure on your FTP server.
See below for the most common cases.

#### Easy case - URL matches server directory structure
Let's say you have a remote website at `https://mysite.com` and you store family photos there.  When you FTP into your server you see the family photos. This means your website URL is also the top-most directory of your remote server's directory structure, called the "root" directory.  Similar to in Linux, the root of the filesystem is `/` - everything is below that, like `/home/pi/allsky`.

Per our recommendations, you create a directory in the root of the remote server called `allsky` using your FTP client, and copy all the files from the Allsky Website to that directory.  The URL to your Allsky Website would be `https://mysite.com/allsky`.  In `ftp-settings.sh` you would set `IMAGE_DIR="/allsky"` (or `IMAGE_DIR="allsky"`, depending on your service provider).  You would also have `KEOGRAM_DIR="/allsky/keogram"`, and so on.


#### More difficult case - URL does not match directory structure
You have the same website URL as above, but when you FTP into your server you don't see the photos; instead, you see a directory with the same name as your user name, for example, `myusername` (the actual directory(s) you see will depend on your service provider).  When you go into the `myusername` directory with your FTP program you see your photos.

> IMPORTANT: In this case your web server is mapping the `htts://myallsky.com` URL to the `/myusername` directory, and you need to FTP items to the `/myusername` directory or anything below it.

You install the Allsky Website in the `/myusername/allsky` directory on the server.  The URL to the Allsky Website is still `https://mysite.com/allsky`, but your `ftp-settings.sh` needs settings like `IMAGE_DIR="/myusername/allsky"` and so on.

Mapping of URLs to directories like this is fairly common on remote servers that are shared by many people.

***
</details>


&nbsp; 
### Certificate errors
<details><summary>Click Here</summary>
&nbsp; 

  * `Host key verification failed`: on the Pi, ssh to your remote server:  `ssh -p 22 username@host` (replacing "username" and "host" with the appropriate values).  The host will display a message and prompt for "yes" or "no".  Enter "yes".  This only needs to be done once for a given host.
  * `Certificate verification: certificate common name doesn't match requested host name "xyz.com"`: There are two ways to fix this:
     1. Create a file called `~/.lftprc` and add `set ssl:check-hostname false` to it.
     2. Set the `LFTP_COMMANDS` variable in `ftp-settings.sh` to `set ssl:check-hostname false`.
     If you expect to execute `lftp` manually the first method is better, otherwise use the second method so all your configuration changes are in one place.
  * `Certificate verification: Not trusted`: Add `set ssl:verify-certificate no` to `LFTP_COMMANDS` or the `~/.lftprc` file as above.
  * If your Pi's IP address changes you may need to remove the previous key from your `~/.ssh/known_hosts` file.

***
</details>


&nbsp; 
### Missing directories on the remote server
<details><summary>Click Here</summary>
&nbsp; 

  * YOU need to create the necessary directories on the remote server.  For example, if `ftp-settings.sh` has `KEOGRAM_DIR=/allsky/keogram`, make sure your remote server has a directory called `/allsky/keogram`.  Note that some servers don't accept the leading "/" so you may need to set `KEOGRAM_DIR=allsky/keogram`.

***
</details>

&nbsp; 
### Still having problems uploading?
<details><summary>Click Here</summary>
&nbsp; 

Try this from the command line and see what messages it produces (replace `XXXXX` with what's in your `ftp-settings.sh` file):  
~~~shell
echo hi > /tmp/test.txt
~/allsky/scripts/upload.sh --debug /tmp/test.txt XXXXX test.txt
~~~
  
This should upload the `/tmp/test.txt` file to the same directory where your images go.  It will also display the directory name it's in as well as the contents of that directory; this can help you determine if your path names are correct or not.

A file called `~/allsky/tmp/x-lftp_cmds.txt` will be created that contains the `lftp` commands used to upload `/tmp/test.txt`.
Look in that file to make sure the username, password, and other information are correct.  If not, fix them in `ftp-settings.sh`.

To see lftp messages line-by-line, enter `lftp` followed by the `enter` key, then copy each line from the `lftp_cmds.txt` file and paste into the terminal window.

***
</details>