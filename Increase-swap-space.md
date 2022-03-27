If you see a **Killed** or a **RETCODE=137** message in `/var/log/allsky.log`, there's a good chance you need to increase the amount of swap you Pi has.

The swap file cannot be in use when increasing it, so make sure you don't try to increase it when a timelapse or another memory-intensive command is being run.

~~~
sudo dphys-swapfile swapoff    # Stops the swap file
sudo nano /etc/dphys-swapfile  # or use your favorite editor if not "nano"
# Set CONF_SWAPSIZE to the number of MB you want.  Try starting with 1024.
# CONF_SWAPSIZE=1024
# Save the file and exit nano:
# Ctrl-X followed by Y then enter
sudo dphys-swapfile setup      # sets up new swap file
sudo dphys-swapfile swapon     # turns on new swap file
~~~

If you are still having problems, try increasing swap size to **2048** MB or even **4096** MB.

A more detailed description of how to increase swap space, including adding multiple swap files, is [here](https://itsfoss.com/create-swap-file-linux/).
