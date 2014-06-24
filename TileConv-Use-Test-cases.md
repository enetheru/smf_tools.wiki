[soures] = space separated list of smt files and images.<br>
[tilemap] = either a UINT image, or an SMF file

* get help information<br>
`tileconv`

* I want to print out information about a SMT's<br>
`tileconv -v [sources]`

* I have a large image I want to turn into an SMT & tilemap<br>
`tileconv -v -o myfile.smt myimage.jpg`<br>
Additionally attempt various permutations of --tileres and --mapsize

* I have a set of images that make up a large image and I want an smt & tilemap<br>
`tileconv -v --mapsize=2x2 --collate -o myfile.smt *.jpg`

* I have a set of images I was to save to the SMT as tiles<br>
`tileconv -v --separate -o myfile.smt *.jpg`

* I have a set of images I want to apend to an existing SMT<br>
`tileconv -v --separate -o existing.smt *.jpg`

* I have an existing map that uses multiple SMT's and I want to consolidate to one SMT<br>
`n/a`

* I have an existing map I wish to mirror<br>
`n/a`

* I have an existing map I wish to rotate<br>
`n/a`

* I have an existing map I wish to scale<br>
`n/a`

* I want to extract all the tiles<br>
`tileconv -v --separate [sources]`

* I want to extract all the tiles in a single image<br>
`tileconv -v --collate --imagesize 1024x1024 [sources]`

* I want to extract an existing map as a single image<br>
`n/a`

* I have a tilemap and wish to construct a large image<br>
`tileconv -v --reconstruct [tilemap] [sources]`

* I want to extract specific tiles as images<br>
`tileconv -v --filter 1,2,10,20-30 --separate [sources]`

* I have a large image and I want to split it into smaller images<br>
`n/a`