SSL (Secure Socket Layers) allows you to use secure `https` URLs on your Pi for your WebUI and/or Allsky Website, instead of the less secure `http`.  This is desirable (really, mandatory) when accessing the Pi from the Internet.  If your Pi is only available on a local network, SSL isn't needed.

Allsky on the Pi uses the **lighttpd** web server, so it needs to be configured to use SSL.
[This page](https://www.itzgeek.com/how-tos/linux/how-to-configure-lets-encrypt-ssl-in-lighttpd-server.html)
describes how to configure and use **Let's Encrypt SSL** with **lighttpd**.

> You may need to to change the permissions of `/etc/letsencrypt/live` in order to be able to read and write and complete the concatenation step. Execute `sudo chmod 640 /etc/letsencrypt/live`.

Notes:
* The Pi runs a version of the **Debian** operating system.
* The **lighttpd** web server is already installed and running so you can skip the step to install it.
* The "document root" of the webserver is `/var/www/html`.
* When you are done, make a copy of the `/etc/letsencrypt` directory and store on something other than your Pi in case your Pi crashes.