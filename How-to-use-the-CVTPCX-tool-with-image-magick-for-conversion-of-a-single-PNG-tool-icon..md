```
#!/bin/bash

# inform about our input
printf "Input: "; identify $1.png

# make sure we have the correct dimensions
convert $1.png -gravity center -crop 15x15+0+0 +repage temp.png

# the "hard" part: remove any transpareny layer
# make sure our bitmap is 8 bit with at most 256 colors
# finally, convert to PCX
# low magenta = "#aa00aa" = 5
# magenta = "#ff55ff" = 13
convert temp.png -background white -flatten temp.png
convert temp.png -depth 8 -colors 256 PNG8:temp.png
convert temp.png $1.pcx
printf "Output: "; identify $1.pcx

# finally, call the CVTPCX methusalem
cvtpcx -G -2 -m0 -Stool -w15 -h15 -n$100 -o$1.goh $1.pcx
```