Welcome to the Joric's Supraland wiki!

**New!** Experimental 3d map: https://joric.github.io/supraland/3d

* Articles in reading order: [[Scripts]], [[Experiments]].
* Interactive map: https://joric.github.io/supraland
* Supraland discord: https://discord.gg/6mXjtS8sQB

### Disclaimer

This project uses some code and media files from [Supra Community](https://github.com/supragamescommunity). Most of the media content is copyrighted by [David Münnich](http://www.david-m.org/). I've developed [[scripts]] to import data from the original game and fixed some bugs. I don't mind if it will be eventually reused by community or anyone else, so all my work is released into public domain. The project's name [Joric's Supraland](https://github.com/joric/supraland) is merely to avoid confusion between projects. I don't mind helping anyone, I just don't have the time for the community work.

### Screenshots

![jorics_supraland_screenshot](https://github.com/joric/supraland/assets/852547/dbe3bf35-bd5a-4f74-aff8-94ee974174fd)

_https://joric.github.io/supraland screenshot, 2024-05-19_

### Assets

The base map for Six Inches Under is `DLC2_Complete.umap`, it includes all other submaps internally (look for `LevelTransform` keys).
The base map size is also included in this umap (look for `MapWorldSize`).

Supraland Crash doesn't have a map in resources so it was captured in the game engine (not by me) in 2048x2048
([raw_image](https://github.com/SupraGamesCommunity/map-slc/blob/11dc702ece83254fe1de1a567c3c3b890147f95d/img/map.jpg)) 
and then upscaled to 8192x8192. It's probably possible to upscale other maps as well, say to 32768x32768 (4x) with something
like [Upscayl](https://upscayl.github.io) but it's quite slow and the size will be 16x (~256 megs for 3 maps).

### Community maps

* https://supragamescommunity.github.io/map-sl (Supraland)
* https://supragamescommunity.github.io/map-slc (Supraland Crash)
* https://supragamescommunity.github.io/map-siu (Supraland Six Inches Under)

### References

* https://github.com/supragamescommunity
* https://github.com/joric/supraland

