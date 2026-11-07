```
from earsketch import *

setTempo(110)

# Add Sounds

fitMedia(COMMON_LOVE_DRUMBEAT_1, 8, 1, 10)

# Effects fade in
setEffect(8, VOLUME,GAIN, -20, 1, 6, 5)

# Fills
fillA = "0-0-----0-0------0-0-----0-0----"

makeBeat(OS_SNARE03, 3, 4, fillA,32)
makeBeat(OS_CLAP01, 3, 4, fillA, 32)
s = RD_RNB_MOOGLEAD_10
slices = [1.0, 1.375, 1.25, 1.5, 2.0, 2.25]
makeBeatSlice(s, 1,5 , "4--03-0-30-10+32", slices)
makeBeatSlice(s, 1,7 , "4--04-0-30-10+32", slices)
setTempo(140, 1, 110, 8)```
