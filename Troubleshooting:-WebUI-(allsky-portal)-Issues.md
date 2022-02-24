
## WebUI doesn't accept your username and password (or you forgot what they are)
If you previously changed the username or password they are stored in encrypted format in a file, so delete the file, which will restore the default values:
```shell
sudo rm -f /etc/raspap/raspap.auth
```


***
## Can't access the WebUI from a browser
For example, you aren't prompted for username and password.
This is usually a settings issue.  Look in `/var/log/lighttpd/error.log` for clues to the problem.

If you are using the Pi's hostname in the URL, for example `http://allsky`, then try using the Pi's IP address,
for example `http://192.168.0.21`.