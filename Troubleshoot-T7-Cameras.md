The T7 camera (an OEM version of the ASI120, available from many resellers) isn't officially supported because it does not work out of the box. If you do decide to try this camera, you do so at your own risk.

We do not know if the camera has a fail-safe boot loader that will prevent the camera from being bricked if a firmware update fails. ZWO states that updating the firmware may result in reduced camera performance. As with all firmware updates, this may damage your camera. Once again, use this camera at your own risk.

The stock firmware uses invalid 1024-byte packets, rather than 512-byte. Plugging in this camera will result in kernel logs similar to this:
```
usb 3-2: new high-speed USB device number 62 using xhci_hcd
usb 3-2: config 1 interface 0 altsetting 0 bulk endpoint 0x82 has invalid maxpacket 1024
usb 3-2: New USB device found, idVendor=03c3, idProduct=120b, bcdDevice= 0.00
usb 3-2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
usb 3-2: Product: ASI120MC
usb 3-2: Manufacturer: ZWOptical company  
usb 3-2: SerialNumber: 00000
```

You should now be experiencing some feelings of regret for buying this camera. Any attempt to actually use the camera will fail, likely producing kernel messages similar to:

```
usb 3-2: reset high-speed USB device number 62 using xhci_hcd
usb usb3-port2: disabled by hub (EMI?), re-enabling...
```

At this point you are likely to feel some combination of desire to return the camera for a refund, and shame at not having heeded this advice.

While we cannot help with the buyer's remorse, the USB errors can be remedied using [ZWO's compatible firmware](https://astronomy-imaging-camera.com/software-drivers). Without this firmware the camera will not work on Linux. Unfortunately, the firmware updater must be run from Windows in order to update USB 2 cameras. ZWO support confirms that it does not work on MacOS or Linux. Additionally, the firmware update requires you to install a specific version of MSVCRT, and also the the ZWO driver package (this is not obvious on the firmware page).

If you do not have windows, you can get a legitimate developer VM image for from Microsoft which may work well enough to reflash the camera. Use your favorite search engine to find a "microsoft windows developer vm image". Then use your favorite search engine to find instructions on enabling USB pass-through for your virtualization platform. We caution you that USB pass-through to VMs has been the source of any number of issues in many different projects, eg. anything that does DSP, timing-critical operations, or device reprogramming.

It has been said that it may be necessary to append `program_usb_boot_mode=0` to `/boot/config.txt` to make this camera work. As this changes some one-time-programmable EPROM - permanently altering your raspberry pi - do not set this unless absolutely necessary (and we don't know why it would be necessary).