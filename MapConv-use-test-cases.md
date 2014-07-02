### creation
* I want to build a blank smf<br>
`mapconv -v -f mymap.smf`

* I have some images I want to build an smf<br>
`mapconv -v --height height.tif --type type.tif --map map.tif --mini mini.tif --metal metal.tif -f mymap.smf`

* I want to tile an existing map<br>
this operation takes an exising map and spits out a new one with XxY times the WidthxHeight and height in a tiling pattern described as mirror, or repeat<br>
TODO `mapconv -v -f mymap.smf --tile 2x2,repeat`

* I want to spin the map<br>
This operation takes a square map and multiplies the width and height by 2, copying and rotating the corner of the map such that it becomes symmetrically rotated. ie make a corner and spin it.<br>
TODO `mapconv -v -f mymap.smf --spin`

### Modification
* I want to change a specific image in my smf<br>
`mapconv -v -f mymap.smf --height/type/map/mini/metal/grass myimage.tif`

* delete/clear a map in the file.<br>
TODO `mapconv -v -f mymap.smf --height/type/map/mini/metal/grass clear`

* append the tile list<br>
TODO `mapconv -v -f mymap.smf --smts smt1.smt,smt2.smt,...,smtn.smt`

* append features<br>
TODO `mapconv -v -f mymap.smf --fatures typelist.csv,featurelist.csv`

### Extraction
* I want to extract the files in my smf<br>
`mapconv -v -e -f mymap.smf`