The following tips assume you are using the latest version of AllSky.  If you are not, please upgrade.

***
### Uploads using FTP/SFTP fail
The most common causes of FTP/SFTP failures are:
* **Certificate errors**
  * `Host key verification failed`: on the Pi, ssh to your remote server:  `ssh -p 22 username@host` (replacing "username" and "host" with the appropriate values).  The host will display a message and prompt for "yes" or "no".  Enter "yes".  This only needs to be done once for a given host.
  * `Certificate verification: certificate common name doesn't match requested host name "xyz.com"`: There are two ways to fix this:
     1. Create a file called `~/.lftprc` and add `set ssl:check-hostname false` to it.
     2. Set the `LFTP_COMMANDS` variable in `ftp-settings.sh` to `set ssl:check-hostname false`.
     If you expect to execute `lftp` manually the first method is better, otherwise use the second method so all your configuration changes are in one place.
  * `Certificate verification: Not trusted`: Add `set ssl:verify-certificate no` to `LFTP_COMMANDS` or the `~/.lftprc` file as above.
  * If your Pi's IP address changes you may need to remove the previous key from your `~/.ssh/known_hosts` file.
* **Missing directories on the remote server**
  * YOU need to create the necessary directories on the remote server.  For example, if `ftp-settings.sh` has `KEOGRAM_DIR=/allsky/keogram`, make sure your remote server has a directory called `/allsky/keogram`.  Note that some servers don't accept the leading "/" so you may need to set `KEOGRAM_DIR=allsky/keogram`.
* **Incorrect settings**
  * Make sure the values you entered into `ftp-settings.sh` are the same as what's on your FTP server, and the username and password are correct.  Single quotes in the password can cause a problem.

**Still having problems uploading?**  
Try this from the command line and see what messages it produces (replace `IMAGE_DIR` with what's in your `ftp-settings.sh` file):  
   * `echo hi > /tmp/test.txt`  
   * `scripts/upload.sh --debug /tmp/test.txt IMAGE_DIR test.txt`    
This should upload the `/tmp/test.txt` file to the same directory where your images go.
Running it will create the `allsky/tmp/lftp_cmds.txt` file that contains the commands used during `lftp`.
Look in that file to make sure the username, password, and other information are correct.  If not, fix them in `ftp-settings.sh`.

To see lftp messages line-by-line, enter `lftp` followed by `enter`, then copy each line from the `lftp_cmds.txt` file and paste into the terminal window.
