## What is an "Overlay"?
An overlay is information that is added on top of each image.  This often includes the time the image was taken, the sensor temperature, and other information.  It can also include any other text or images you want.

You can add text to an image automatically or manually, or add images and drawings manually.

### Automatically add text
<details><summary>Click here</summary>

**NOTE:** The RPiHQ camera currently has _very_ limited text overlay capabilities.  A version that resolves that is forthcoming.

AllSky is able to automatically add text to an image.  In the WebUI under the **Image overlay settings** section, look for the "Show" settings, like **Show Exposure**.  Turning any of these settings on will cause that information to be added to the overlay. You can also add your own line of text using the **Text Overlay** setting.  This line is added after the optional time and before the "Show" data.

Allsky can also add text from a file you create - see the **Extra Text File** and **Max Age Of Extra** settings.  The AllSky Software reads the **Extra Text File** file and overlays the contents onto your images.  The file can have multiple lines.  The **Max Age Of Extra** setting determines how old the file can be before it is no longer use.  Set it to **0** to always display the information.  This file can contain static information that is rarely updated, or can contain data that is updated regularly by a script you write.  For example, weather information.  If your script updates the file every, for example, one minute, you might want to set the **Max Age Of Extra** setting to 5 minutes so it doesn't display outdated information.

When considering what to include in the file, remember the size of your image - do you care if the text covers the image, for example?
The contents of the text file will go below the optional time, sensor temperature, and other information.

You can format the text that's displayed.  The optional time and **Text Overlay** lines are formatted using the **Font Color** and other settings; the remaining data is formatted with the **Small Font Color** setting.  Note that the small font's size is 80% of the size of the large fonts. Sorry, but the 80% is not user-settable, but with a big enough donation that could change :-).
You'll want to play around with these values to get the best results based on your sensor size, cropping, resizing, etc.
***
</details>

### Manually add text, images, and/or drawings
<details><summary>Click here</summary>

The sky's the limit in terms of what text, images, and drawings you can manually add to an Allsky image.
The `convert` command is a great way to add these.  Below are _some_ of the options, but execute `convert --help` to see all of them.  [This page](https://legacy.imagemagick.org/Usage/annotating/) has some good example.  [This page](https://imagemagick.org/script/convert.php) and [this page](https://imagemagick.org/script/command-line-options.php) are great resources for options.

**NOTE:** If you create a script to add something to an image, there is currently no way to have that script automatically called after an image is written to disk.  We are looking at ways to accomplish that.

When specifying the starting location of the text or image, remember that 0,0 is the upper left pixel of the AllSky image.

In general, the `convert` command takes an input image, a set of operations to perform, and an output image.  The simple example below will write "Hello World!" in white, helvetica, 60 pixel font starting 0 pixels from the left and 300 pixels from the top of the image called "input_image.png" and write it to "output_image.png".

```
convert -font helvetica -fill white -pointsize 60 -draw "text 0,300 'Hello World!'" input_image.png output_image.png
```
Some options you may find useful:

| **Option**  | **Description** |
| :------ | :---------- |
| -draw | Allows adding text and all sorts of shapes to an image.  See [this page](https://imagemagick.org/script/command-line-options.php#draw).
| -weight &lt;font weight&gt; | See [here](https://imagemagick.org/script/command-line-options.php#weight) for a list of possible weights, such as **bold**.
| -fill &lt;color&gt; | text color
| -stroke &lt;color&gt; | text stroke (i.e., outline) color
| -strokewidth &lt;number&gt; | width of -stroke in pixels
| -pointsize &lt;number&gt; | size of text in pixels
| -gravity &lt;north/south/east/west/center/northeast&gt; | Specifies where the text should be placed.  It's needed if specifying and exact text position (for example, using "0,300" in the sample command above).
| -font &lt;name&gt; | Name of the font to use, for example "helvetica", "arial", etc.
| -background Khaki label:"some text" | creates TWO files with "-0" (contains "some text") and "-1" (the input picture) endings.
| -rectangle &lt;width,height,x,y&gt; | Creates a rectangle and is usually used with "-fill &lt;color&gt;" before it.
| -undercolor &lt;color&gt; | similar to using "-fill <color> -rectangle <width,height,x,y>" but with no padding

Notes:
* &lt;color&gt; can be a word like "white" or a hex value without opacity like "#ff44aa" or with opacity like "#ff44aa88" (where "88" is the opacity - "00" is transparent, "ff" is opaque)

</details>