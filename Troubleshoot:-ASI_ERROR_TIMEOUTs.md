### ASI_ERROR_TIMEOUT messages in log file

If images are not being taken with your ZWO camera and you see many `ASI_ERROR_TIMEOUT` messages in the `/var/log/allsky.log` file, try the steps below.  The exact reason for these messages is unclear, although it's often due to incorrect USB settings or excessive voltage drop going to the Pi or the camera.  Long or thin wires can cause a voltage drop big enough that the camera has problems producing an image.

Additionally, some cameras have buggy firmware that causes image acquisition to fail, even when other operations succeed. This condition may persist through a restart of allsky.

If you are seeing lots of ASI_ERROR_TIMEOUT messages (an occasional one can be ignored) try the following, in this order:

1. If you have easy access to your Pi:
   * Check if there is moisture or water in it and if so, let it dry out for a couple days.  This solved weird problems for some people, such as 60 second exposures finishing in 2 seconds, and continual ASI_ERROR_TIMEOUT messages.
   * Unplug and replug the camera to fully reboot it.
   * Move the camera to a different port or from a USB 2 port to USB 3 or vice versa. 
1. If you don't have easy access to the Pi **and you have the `uhubctl` command installed on your Pi**, power-cycle the port with <br>`sudo uhubctl -a cycle -l $(grep -l 03c3 /sys/bus/usb/devices/*/idVendor | cut -d / -f 6 | sed -Ee 's/(.*)[.]([0-9]+)$/-l \1 -p \2/')`.  
   You can get the `uhubctl` command by executing `sudo apt-get install uhubctl`.
1. Change the USB settings.  In the WebUI, click on the `Camera Settings` link and look for the `USB Bandwidth` setting.  Try increasing and decreasing it, and try turning `Auto USB Bandwidth` on and off.  You will have to click on the `Show advanced options` button at the bottom of the page in order to view the USB options.
1. See if the system is in under-voltage mode or is throttling which could lead to insufficient power getting to the camera.  In the WebUI, go to the "System" page; it will display the throttle and under voltage status.
    If you are getting under-voltage, [this power unit](https://lifepo4wered.com/lifepo4wered-pi.html) may help.  Or use a more powerful power supply or power cables with thicker wires.

1. If you have easy access to your Pi and have a spare powered USB hub, plug the hub into your Pi and a power source, and plug the camera into the hub.  This will usually resolve any power issues with the camera.
1. If you have a Windows PC, plug the camera into it and use the ZWO software that came with the camera to see if it also has problems.  If it does, it's likely a hardware issue.
1. Revert to the pre-0.8 exposure method.  In the WebUI, click on the `Camera Settings` link.  At the bottom of the page click on the `Show advanced options` link and look for the `Version 0.8 Exposure` setting.  Set it to `No` and click on the `Save settings` button.  If it was already set to `No`, set it to `Yes`.
1. The above changes work for almost everyone.  If they don't work for you, do the following:  
   * `sudo systemctl stop allsky`  
   * `sudo truncate -s 0 /var/log/allsky.log`  
   * `sudo systemctl start allsky`  
   * Let it run until you notice you are not getting pictures.  
   * `sudo systemctl stop allsky`  
   * Create an Issue and attach (do not copy/paste) `/var/log/allsky.log`.


***
IGNORE THESE NOTES FOR NOW:

Try adding ` swiotlb=131072` to end of the line in `/boot/cmdline.txt`, then reboot.  
This increases the number of USB buffers from 32 to 128 and might be needed for cameras with very large sensors like the ASI294MM (8288 x 5644) @ 16 bits.
32  buffers * 1024 bytes/buffer =  32768 bytes.
128 buffers * 1024 bytes/buffer = 131072 bytes.  
Prior to this change the contents of `/sys/kernel/debug/swiotlb/io_tlb_used` was hitting the maximum of 32768 bytes.  After the change it was hitting a maximum of about 46000.

Enable `DebugPrint` in `~/.ZWO/ASIconfig.xml` by changing the `00` to `01`, then restart Allsky.  A LOT of lines will be added to /var/log/allsky.log, so be sure to set it back to `00` when done testing.  The extra log entries may offer some insight into causes of the exposure failures.