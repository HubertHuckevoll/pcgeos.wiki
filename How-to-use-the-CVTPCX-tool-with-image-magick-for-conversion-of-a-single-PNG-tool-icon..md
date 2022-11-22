`
    #!/bin/bash  
    convert $1.png -gravity center -crop 15x15+0+0 +repage $1.png  
    convert $1.png -depth 8 $1.pcx  
    convert $1.png -colors 256 $1.pcx  
    identify $1.pcx  
    cvtpcx -G -2 -m0 -Stool -w15 -h15 -n$1 -o$1.goh $1.pcx  
`