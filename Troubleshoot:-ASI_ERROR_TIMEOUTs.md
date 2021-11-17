### Images aren't saved due to ASI_ERROR_TIMEOUT
In prior versions of AllSky Software the ZWO camera's video mode was turned on when the AllSky Software started and was turned off when the Software stopped.  This meant the cameras was working all the time, even in between pictures, which resulted in a hotter camera.  Version 0.8 of the AllSky Software changed this to start video mode, take a picture, then stop video mode.  Although this resulted in a large decrease in sensor temperature, on some cameras it resulted in ASI_ERROR_TIMEOUTs which kept images from being saved.

Additionally, some cameras may have buggy firmware that causes image acquisition to fail, even when other operations succeed. This condition may persist through a restart of allsky.

If you are having these problems (an occasional message can be ignored) try the following, in this order:

1. If you have easy access to your Pi, unplug and replug the camera to fully reboot it. If not, you can power-cycle the port with <br>`sudo uhubctl -a 2 $(grep -l 03c3 /sys/bus/usb/devices/*/idVendor | cut -d / -f 6 | sed -Ee 's/(.*)[.]([0-9]+)$/-l \1 -p \2/')`
1. Change the USB settings.  In the WebUI, click on the `Camera Settings` link and look for the `USB Bandwidth` setting.  Try increasing and decreasing it, and try turning `Auto USB Bandwidth` on and off.  If you are not using the WebUI, edit the `usb` and `autousb` settings in the `settings_ZWO.json` file and restart the service.
1. See if the system is in under-voltage mode or is throttling which could lead to insufficient power getting to the camera:
    * `vcgencmd get_throttled`
    * `throttled=0x0` means no throttling is happening, which is what you want.
    ~~~
      111100000000000001010
      ||||             ||||_ under-voltage [bit 0]
      ||||             |||_ currently throttled [bit 1]
      ||||             ||_ arm frequency capped [bit 2]
      ||||             |_ soft temperature reached [bit 3]
      ||||_ under-voltage has occurred since last reboot [bit 17]
      |||_ throttling has occurred since last reboot [bit 18]
      ||_ arm frequency capped has occurred since last reboot [bit 19]
      |_ soft temperature reached since last reboot [bit 20]
    ~~~
    If you are getting under-voltage, [this power unit](https://lifepo4wered.com/lifepo4wered-pi.html) may help.  Or use a more powerful power supply or power cables with thicker wires.

1. If you have easy access to your Pi:
   * Move the camera to a different port or from a USB 2 port to USB 3 or vice versa.
   * If you have a powered USB hub, plug the hub into your Pi and a power source, and plug the camera into the hub.  The ASI_ERROR_TIMEOUT messages are sometimes caused by insufficient power going to the camera.
1. Revert to the pre-0.8 exposure method.  In the WebUI, click on the `Camera Settings` link.  At the bottom of the page click on the `Show advanced options` link and look for the `Version 0.8 Exposure` setting.  Set it to `No` and click on the `Save settings` button.  If you are not using the WebUI, edit the `newexposure` setting in the `settings_ZWO.json` file and restart the service.
1. The above changes work for almost everyone.  If they don't work for you, do the following:  
   * `sudo systemctl stop allsky`  
   * `sudo rm -f /var/log/allsky.log`  
   * `sudo systemctl start allsky`  
   * Let it run until you notice you are not getting pictures.  
   * `sudo systemctl stop allsky`  
   * Create an Issue and attach (do not copy/paste) /var/log/allsky.log.


***
IGNORE THESE NOTES FOR NOW:

Try adding ` swiotlb=131072` to end of the line in `/boot/cmdline.txt`, then reboot.

This increases the number of USB buffers from 32 to 128 and might be needed for cameras with very large sensors like the ASI294MM (8288 x 5644) @ 16 bits.
32  buffers * 1024 bytes/buffer =  32768 bytes.
128 buffers * 1024 bytes/buffer = 131072 bytes.

Prior to this change the contents of `/sys/kernel/debug/swiotlb/io_tlb_used` was hitting the maximum of 32768 bytes.  After the change it was hitting a maximum of about 46000.

Enable `DebugPrint` in `~/.ZWO/ASIconfig.xml` - path depends on the user accessing the camera, but may offer some insight into causes of exposure failure.