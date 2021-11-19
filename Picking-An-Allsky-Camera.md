If you have any other ideas, please let us know by clicking on the "Discussions" link above.

Your budget will often be the overriding factor when picking a camera.  The Raspberry Pi HQ (RPiHQ) camera is relatively inexpensive and produces good images but can only be used with a Pi.  Many people choose ZWO cameras because they are familiar with them or they have a spare one lying around, and they may use their allsky camera for astrophotography as well.

* Good results can be had with the most inexpensive ZWO monochrome camera (ASI120MM, 1280x960), although a lot of people complain about the noise and dark pixels in those cameras.
* Larger sensors (for example the ASI178MC @ 3096x2080) require more memory to produce timelapses, so you may need to follow the suggestions at [this page](https://github.com/thomasjacquin/allsky/wiki/Troubleshooting:-timelapse).
* Newer cameras tend to produce less noise, but not always.
* Different cameras have different dynamic ranges (the difference between the brightest and darkest parts).  Increasing a camera's gain will produce brighter, noisier images with less dynamic range.
* For allsky use, an extremely high resolution usually isn't needed since the lens and dome will cause some amount of distortion that will negate the benefits of high resolution.
* The choice of mono versus color is a personal one. Mono cameras are usually more sensitive so require shorter exposures, but many people prefer color for its more "natural" look, especially during the day.
* ZWO cameras usually have a 60 second auto-exposure limit.  That may not matter much in practice since shots longer than that will usually produce noticeable star trailing.
* The "T7C" camera is a clone of the ASI120MC-mini. It's a USB2 device with a weird firmware that does not work with Linux hosts, and that requires a windows machine to make useful.