# Uploads using FTP/SFTP fail
The most common causes of FTP/SFTP failures are:


### Incorrect settings
<details><summary>Click Here</summary>
&nbsp; 

Make sure the values you entered into `ftp-settings.sh` match the directory structure on your FTP server, and the username and password are correct.  Single quotes in the password can cause a problem.

#### Easy case - URL matches server directory structure
Let's say you have a remote website at **https://myallsky.com** and you store family photos there.  When you FTP into your server you see the family photos. This means the main URL (**https://myallsky.com**) is also the main directory of your website's directory structure, called the "root" directory.  Similar to in Linux, the root of the filesystem is "/" - everything is below that, like "/home/pi/allsky".

You installed the Allsky Website in the root of your website in a sub-directory called **allsky**, per recommendations.  The URL to your Allsky Website would then be **https://myallsky.com/allsky**.  Your `IMAGE_DIR` would be either **/allsky** or **allsky**, depending on your service provider.  The `KEOGRAM_DIR` would be **/allsky/keogram** or **allsky/keogram**, depending on your provider.  And so on.


#### More difficult case - URL does not match directory structure
You have the same URL as above, but when you FTP into your server you don't see the photos; instead, you see a directory with the same name as your user name, for example, **myusername** (this is only an example - you may see some other directory(s), depending on your service provider).  Once you go into that directory with your FTP program you see your photos.
> IMPORTANT: In this case your web server is mapping the **htts://myallsky.com** URL to its internal **/myusername** directory, and you need to FTP items to the **/myusername** directory or anything below it.

You install the Allsky Website in the **myusername** directory on your remote server.  The URL to the Allsky Website is still **https://myallsky.com/allsky**, but your `IMG_DIR

This means the top most URL (**https://myallsky.com**) is also the top-most directory of your website's directory structure, called the "root" directory.

***
</details>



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



### Missing directories on the remote server
<details><summary>Click Here</summary>
&nbsp; 

  * YOU need to create the necessary directories on the remote server.  For example, if `ftp-settings.sh` has `KEOGRAM_DIR=/allsky/keogram`, make sure your remote server has a directory called `/allsky/keogram`.  Note that some servers don't accept the leading "/" so you may need to set `KEOGRAM_DIR=allsky/keogram`.

***
<details>


### Still having problems uploading?
<details><summary>Click Here</summary>
&nbsp; 

Try this from the command line and see what messages it produces (replace `IMAGE_DIR` with what's in your `ftp-settings.sh` file):  
   * `echo hi > /tmp/test.txt`  
   * `scripts/upload.sh --debug /tmp/test.txt IMAGE_DIR test.txt`    
This should upload the `/tmp/test.txt` file to the same directory where your images go.
Running it will create the `allsky/tmp/lftp_cmds.txt` file that contains the commands used during `lftp`.
Look in that file to make sure the username, password, and other information are correct.  If not, fix them in `ftp-settings.sh`.

To see lftp messages line-by-line, enter `lftp` followed by `enter`, then copy each line from the `lftp_cmds.txt` file and paste into the terminal window.

***
</details>