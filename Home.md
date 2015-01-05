== smt flow ==
![](http://i.imgur.com/6H3QIHw.png)
== examples ==

=== both ===
* build map with only height and diffuse

=== smf_info ===
* <code>smf_info -v -f filename.smf </code>
=== smf_cc ===
=== smf_decc ===

=== smt_info ===
* <code>smt_info -v -f filename.smt </code>
=== smt_cc ===
* split and scale from single image
* merge split and scale from multiple images
* merge split and scale from mixed files smt and images
* collate multiple images
* collate multiple smt's
* collate mixed images and smt's
* collate multiple sources filtered by tilemap
=== smt_decc ===
* into one large image using a csv map
* into one large image using a smf map
* into one large image sqrt(numTiles)
* into individual tiles
* into custom imagesize
* into custom tiles and custom imagesize


==== Create an smf with only a height and diffuse image ====
==== Create an smf with all options ====
==== Extracting all the images in an smf ====

=== tileconv ===
==== Display Information ====
When you just want to see information about the the smt<br>
<code>tileconv -v -i smtFile.smt</code>

==== Construct from a single image ====
When you have a large image you want to turn into tiles

==== Construct from Image Sequences/Segments ====
You have rendered out some large terrain into a sequence of images that you want to turn into tiles.<br>
<code>tileconv --sources=image_{00..07}_{00..07}.jpg --stride 8 -o my_smt</code>

==== Construct from a set of images ====
When you have a set of images that are tiles that you want to add to an smt

==== Append images as tiles ====
When you want to add more tiles to an smt

==== Extract - reconstruct ====
You want to reconstruct the large diffuse image<br>
There are two ways, giving a tilemap or an smf as a way to piece together the tiles in the correct order.<br>
<code>tileconv -i smtfile.smt --tilemap tilemap.exr -e -o "outputPrefix"</code><br>
<code>tileconv -i smtfile.smt --tilemap smfFile.smf -e -o "outputPrefix"</code>

==== Extract - collate ====
You want to extract the tiles into one large image<br>
<code>tileconv -i smtFile.smt -e</code>

==== Extract - individual ====
you want to extract the tiles into individual images.