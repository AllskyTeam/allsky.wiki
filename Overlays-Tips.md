## What is an "Overlay"?
The overlay is text that is added on top of each image.  This often includes the time the image was taken, the sensor temperature, and other information.

## MORE TO COME - how to use them, and how to configure them.


### How to add weather and other data to images
<details><summary>Click here</summary>
With ZWO cameras you can do this if you have a way to get that information into a text file.  The AllSky Software reads that file and overlays the contents onto your images.  The file can have multiple lines.

When considering what to include in the file, remember the size of your image - do you care if the text covers the image?
The contents of the text file will go below the optional time, sensor temperature, and other information.

For more information, see the `Extra Text File` setting in the WebUI.

A manual way to do it is described in this [article](https://stackoverflow.com/questions/23236898/add-text-on-image-at-specific-point-using-imagemagick).
</details>