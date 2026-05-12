# Modding MMapper
MMapper looks up resources within a configurable path before it falls back to a default texture. This means that MMapper can be modded to use your own resources if you have the right filename in the right path when MMapper starts up.

## Default Paths
| OS | Path |
|---|:---|
| Windows  | `C:/Users/<USER>/Documents/MMapper/Resources` |
| Mac | `~/Documents/MMapper/Resources` |
| Linux | `~/Documents/MMapper/Resources` |

In order to replace some of the textures you need to have a correct path. The general steps for modding would be:

1. Look up the default path for my OS and create the `Resources` directory if it is missing.
1. Create a `pixmaps` directory within the `Resources` directory
1. See what files are moddable at [pixmaps](https://github.com/MUME/MMapper/tree/master/src/resources/pixmaps), [images](https://github.com/MUME/images), and [audio](https://github.com/MUME/audio)
1. Decide what you want to mod. For instance, let's see if we can modify the Aggressive mobile texture to look like a cow.
1. Download [mob-milkable.png](https://raw.githubusercontent.com/MUME/MMapper/master/src/resources/pixmaps/mob-milkable.png) and copy it into the `pixmaps` folder and rename the file to `mob-aggmob.png`
1. Restart MMapper and see all the cows.

## Best Practices
Image dimensions should be powers of two and have a transparency layer if they are intended to be transparent.

The description widget uses rooms of the following format:
* Room art: `rooms/<mapid>.jpg`
* Area art: `areas/<normalized-area>.png`
  * Normalization: lowercase, remove the first "the ", convert Latin-1 to ASCII, replace spaces with -
  * Example: `the Lhûn Valley` → `areas/lhun-valley.bmp`
  * Images can be either PNG, JPG, or BMP formats.

Audio is found in the following format:
* Sounds: `sounds/<name>.mp3`
* Area music: `areas/<normalized-area>.mp3`
  * See above normalization rules for images.

## Community Mod Packs
* [Gefe/Rik's Maps Retro Tileset](https://github.com/octavia-mc/gefe-rik-mmapper-tileset/releases/tag/v0.1)
* [Gray's Maps Retro Tileset](https://github.com/Sunnyl75/Gray-s-Map-Tileset)
* [PandoraMapper Tileset](https://drive.google.com/file/d/1vgEqAct8P6aqfRk14Z-myNmrlpZf-xen/view?usp=drive_link)
* [Shimrod's Season Tileset](https://github.com/Sunnyl75/Shimrod-s-Mmapper-Seasons-Tileset)
* Add yours here!