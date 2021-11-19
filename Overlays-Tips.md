## What is an "Overlay"?
An overlay is information that is added on top of each image.  This often includes the time the image was taken, the sensor temperature, and other information.  It can also include any other text or images you want.

You can add text to an image automatically or manually, or add images manually.

### Automatically add text
<details><summary>Click here</summary>

**NOTE:** The RPiHQ camera current has _very_ limited text overlay capabilities.  We are working to fix that so it has the same capabilities as ZWO cameras.

AllSky is able to automatically add text to an image.  In the WebUI under the "Image overlay settings" section, look for the "Show" settings, like "Show Exposure".  You can also add a line of text using the "Text Overlay" setting.  This line is added after the "Show" data.

Allsky can also add text from a text file you create - see the "Extra Text File" and "Max Age Of Extra" settings.  The AllSky Software reads the "Extra Text File" file and overlays the contents onto your images.  The file can have multiple lines.  The "Max Age Of Extra" setting determines how old the file can be before it is no longer use.  Set it to 0 to always display the information.  This file can contain static information that is rarely updated, or can contain data that is updated regularly by a script you write.  For example, weather information.  If your script updates the file every, for example, one minute, you might want to set the "Max Age Of Extra" setting to 5 minutes so it doesn't display outdated information.

When considering what to include in the file, remember the size of your image - do you care if the text covers the image?
The contents of the text file will go below the optional time, sensor temperature, and other information.

You can format the text that's displayed.  The optional time and "Text Overlay" line are formatted using the "Font Color" and other settings; the remaining data is formatted with the "Small Font Color" setting.  Note that the small font's size is 80% of the size of the large fonts.
You'll want to play around with these values to give you the best results based on your sensor size, cropping, resizing, etc.
***
</details>

### Manually add text and/or images
<details><summary>Click here</summary>

The sky's the limit in terms of what text and images you can manually add to an Allsky image.
The `convert` command is a great way to add text and images.  Below are _some_ of the options but execute `convert --help` to see all of them.  [This page](https://legacy.imagemagick.org/Usage/annotating/) has some good example.

When specifying the starting location of the text or image, remember that 0,0 is the upper left pixel of the AllSky image.

In general, the `convert` command takes an input image, a set of operations to perform, and an output image.  The simple example below will write "Hello World!" in white, helvetica, 60 pixel font starting 0 pixels from the left and 300 pixels from the top of the image called "input_image.png" and write it to "output_image.png".

```
convert -font helvetica -fill white -pointsize 60 -draw "text 0,300 'Hello World!'" input_image.png output_image.png
```
Some options you may find useful:

* -weight <bold|italics|?>
* -fill <color> : text color
* -stroke <color> : text stroke (i.e., outline) color
* -strokewidth <number> : width of -stroke in pixels
* -pointsize <number>: size of text in pixels
* -gravity <north|south|east|west|center> : not needed if specifying exact text position
* -font <name> : name of font to use
* -background Khaki label:"some text" : creates TWO files with "-0" (contains "some text") and "-1" (the input picture) endings.
* -append : ?
* -rectangle <width,height,x,y> : usually used with "-fill <color>" before it
* -undercolor <color> : similar to using "-fill <color> -rectangle <width,height,x,y>" but with no padding

Notes:
* <color> can be a word like "white" or a hex value without opacity like "#ff44aa" or with opacity like "#ff44aa88" (where "88" is the opacity - "00" is transparent, "ff" is opaque)
* <font_name> : for example, "helvetica", "arial", etc.

</details>