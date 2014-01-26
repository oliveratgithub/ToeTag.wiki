> *Figured out by [Pete McCormick](http://debian.fmi.uni-sofia.bg/~sergei/cgsr/docs/pak.txt)*

## PAK file structure
### Header
* (4 bytes) signature = 'PACK' 
* (4 bytes, int) directory offset
* (4 bytes, int) directory length

### Directory
* (56 bytes, char) file name
* (4 bytes, int) file position
* (4 bytes, int) file length

### File at each position (bytes, char) file data
* Description - The signature must be present in all PAKs; it's the way Quake knows its a real PAK file.
* The directory offset is where the directory listing starts, and the length is its length.

In the actual directory listing, there are three options which are repeating until the running total of the length (incremented by 64) is reached:

1. 56 bytes of a name
1. the file's position
1. and length.

If the directory length mod 64 is not a even number, you know there is something wrong with the file. And directories are just handled by a making the name something like `/foobar/yeahs.txt`. Short and simple.

## Tips for writing PAK files
Put the directory entry at the end of the file, so if you added a file, you'd just rewrite the small directory entry instead of all the data.  

## Limitations
The PAK file limit is unknown. Don't create too many though :) I would think around a 1000, perhaps 2000 entries (in which case, 2048 would be reasonable)

## Quake 1 PAK file identifier
Quake 1 specifics on PAK files (content wise). If the file `/gfx/pop.lmp` is present and contains a Quake logo (extract from your own pak1.pak file), Quake considers the game as registered, otherwise it's a shareware. If it's shareware, the ending screen in `end1.bin` is displayed (character, screen buffer colour format). If registered, `end2.bin` is displayed.