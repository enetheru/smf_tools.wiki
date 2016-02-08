smt_convert takes a 'set of images'+ 'a map' on how to arrange the images to form a large image, and converts it to 'set of images'+ 'a map'. wait.. what?

In practical terms
------------------
### The input may be:
* a single image, and the map implicitly refers only to the single image.
* images which make up a large image and the map implicit in that they are arranged consecutively
* a set of image tiles, and the map a specifying how to arrange them.

The process in-between basically looks at what area of the source reconstructed image to export, copies the data from the relevant input images into a new image, scales it  to the appropriate size, and then exports it.

### the output may be:
* a single image
* a set of images, and a map with consecutive numbering
* a set of images, and a map specifying how to arrange them

The input image sources can be either smt files or anything that OpenImageIO can handle, and the export can be an smt file or tif images.

Practical usage scenario's
--------------------------
* I have a large rendered image I want to turn into an smt for use with smf
* I have a series of images i want to turn into an smt for use with smf
* I have an existing smf+smt map and I want to scale it up/down in size
* I have a tile based map generated from a program like [Tiled](http://www.mapeditor.org/) and I want to turn it into an smf+smt

This may seem silly after reading it, but if the input tiles are 1024x1024 pixels, and the export tiles are 32x32 then it can become a pretty useful way to convert tile based images quickly.

Working with huge images eg 10kx10k upwards is pretty painful, so being able to process these piecemeal is pretty handy.

the spring engine internally works with 1024x1024 patches of diffuse texture, a map of 2x2 size = diffuse of 1024x1024

the engine can typically handle map sizes of upto 32x32(16384x16384 px) moderately, and 64x64ish(32768x32768 pixels) maximum, some maps can be squeued in the direction of 128x8(131072x8192 pixels) etc.

these image sizes are awkward to work with, and typically are outputted by renderers like world machine and blender etc. most of the time though applications aren't built to deal with images this size and attempt to put the whole image in RAM.
with RGBA8, that's 32 bits per pixel, a 1024x1024 image is 4MB, a 32x32 map image is 1 gig, a 64x64 map is 4 gig, for just 4 channels, rendering apps have so many more passes they can output, so it quickly uses up all the RAM available.

working with portions of an image, is much easier.

typical/standard usage patterns
* huge exact size images
* same as above but taking advantage of scaling
* tile based images(usually exported from an application)
* consolidating from multiple tile sources
