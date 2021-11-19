## What is an "Overlay"?
The overlay is text that is added on top of each image.  This often includes the time the image was taken, the sensor temperature, and other information.

## MORE TO COME - how to use them, and how to configure them.


## How to add your own text to images
<details><summary>Click here</summary>
There are a couple ways to add text to an image.

### Automatically
With ZWO cameras you can do this if you have a way to get that information into a text file.  The AllSky Software reads that file and overlays the contents onto your images.  The file can have multiple lines.

When considering what to include in the file, remember the size of your image - do you care if the text covers the image?
The contents of the text file will go below the optional time, sensor temperature, and other information.

For more information, see the `Extra Text File` setting in the WebUI.

## Manually
A manual way to do it is described in this [article](https://stackoverflow.com/questions/23236898/add-text-on-image-at-specific-point-using-imagemagick).

When specifying the starting location of the text, remember that 0,0 is the upper left pixel of the image.

`convert -font helvetica -fill white -pointsize 60 -gravity center -draw "text 0,300 'TEXT TO BE DISPLAYED'" input_image.png output_image.png `
* -weight bold|italics|?
* -fill white : text color, can specify as a word (e.g., "white" or a hex value
* -pointsize 40 : size of text in pixels
* -gravity north|south|east|west : not needed if specifying exact text position


</details>