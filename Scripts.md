## supraland-parser.py

This is based on [UE4Parse](https://github.com/MinshuG/pyUE4Parse.git) json output format.
Current version is pyUE4Parse commit `90e309b`.

* Current version: https://github.com/joric/supraland/blob/main/scripts/supraland_parser.py
* Launcher: https://github.com/joric/supraland/tree/main/scripts/run.cmd

### How to run

* Install UE4Parse module: `pip install git+https://github.com/joric/pyUE4Parse.git`
* Install dependencies: `pip install mathutils aes`
* Run `run.cmd`, follow onscreen instructions.

Note that you have to export levels first, they are large (100+ mb) json files, stored in %temp% directory. Script uses them to export a smaller marker json files (about 300k) that can be used in the interactive map.

### Textures

Script exports some maps, you also can export all images in FModel, right click on Materials, "Save Folder's Packages Textures".

* SupralandSIU/Content/Materials/HUDItems.
* SupralandSIU/Content/Blueprints/PlayerMap/Textures
* SupralandSIU/Content/Blueprints/Levelobjects

### Transforms

SIU introduces areas, each area has its own world matrix. you have to transform objects accordingly.
Properties for all STU areas (i.e. names/transforms) are stored in the base area, DLC2_Complete.

### Jumppads

I've checked the map around some of the notable landing points, there's nothing indicating target points.
My guess is jump pads show a parabola curve in editor so you can adjust the landing point visually
(varying velocity parameters of the pad) but there's no explicit target ([confirmed](https://discord.com/channels/411867412045103104/569634940329787452/1241398379754426439)).

Having a velocity and a direction combined as (vx, vy, vz) you can launch a projectile using fixed timestep:

```js
// vx - no change
// vy - no change
vz -= g * dt
x += vx * dt;
y += vy * dt;
z += vz * dt;
```

Mass doesn't affect the trajectory, but g (~9.8) needs altering, probably because of the [crazy scaling](https://discord.com/channels/411867412045103104/569634940329787452/1009919437681459271) (the player is 0.2mm or so and the huge kid is like 20cm). Something like g * 95 works. It's also impossible to guess where the projectile lands without a collision geometry. Building a heightmap out of
all the markers could help.

Properties are:

```json
  {
    "Type": "Jumppad_C",
    "Name": "Jumppad96",
    "Outer": "PersistentLevel",
    "Properties": {
      "Velocity": {
        "X": 4800.0,
        "Y": 250.0,
        "Z": 3500.0
      },
      "RelativeVelocity": 8700.0,
      "AllowTranslocator": false,
      "PreviewPathTime": 15.0,
      "CenterActor": true,
      "Is Activated?": true,
      "DisableMovementInAir": false,
    }
  }
```

You can get proper launcher direction from its matrix (column 3).
Some jumppads don't have compound velocity, oddly Jumppad63/Supraland doesn't have any velocity at all (must be default).

Not sure how red and blue launchers are different. From the game: _Orange jumppads take mid air control from you, blue ones let you steer, jump or stomp._ The first Supraland launchpad right after the village gates is blue but doesn't allow strafing.

This is red one and blue one accordingly:

```json
   "name": "Jumppad79",
      "Velocity": {
        "X": 0.0,
        "Y": 0.0,
        "Z": 1650.0
      },
      "RelativeVelocity": 1000.0,
      "Material": {
        "ObjectName": "MaterialInstanceDynamic_0",
      }

   "name": "Jumppad266",
      "Velocity": {
        "X": -2400.0,
        "Y": -5200.0,
        "Z": 2100.0
      },
      "RelativeVelocity": 5600.0,
      "AllowStomp": true,
      "PreviewPath": true,
      "PreviewPathTime": 6.0,
      "Material": {
        "ObjectName": "MaterialInstanceDynamic_0",
        }

```

There are two types: _DavidM: the legacy stuff uses a 3d velocity, the newer ones a direction and velocity._ ([discord](https://discord.com/channels/411867412045103104/569634940329787452/1241407899436322876))

Here are some examples, the choice of vector and scalar is looked up in the Supraland community map (it shows jump targets).

Jumppad2_49 (uses vector velocity):

```json
      "RelativeVelocity?": false,
      "Velocity": {
        "X": 2550.0,
        "Y": 5200.0,
        "Z": 2100.0
      },
      "RelativeVelocity": 6000.0,
      "AllowStomp": true,
      "PreviewPath": true,
      "PreviewPathTime": 6.0,
```

Jumppad97 (uses scalar velocity):

```json
      "Velocity": {
        "X": 4800.0,
        "Y": 250.0,
        "Z": 3500.0
      },
      "RelativeVelocity": 8700.0,
      "AllowTranslocator": false,
      "PreviewPath": true,
      "PreviewPathTime": 15.0,
```

Jumppad_266 (uses vector velocity):

```json
      "Velocity": {
        "X": -2400.0,
        "Y": -5200.0,
        "Z": 2100.0
      },
      "RelativeVelocity": 5600.0,
      "AllowStomp": true,
      "PreviewPath": true,
      "PreviewPathTime": 6.0,
```

The `RelativeVelocity?` flag doesn't seem to matter (there are pads that use vector without that, e.g. Jumppad_266).

Need investigating, why Jumppad97 uses scalar, but Jumppad_266 uses vector, there must be a version flag or something.

For now it seems that the only property indicating legacy pad is `AllowStomp`.

The underscore in the name is not it (e.g. `Jumppad8` is vector, `Jumppad90` is scalar).

I mark legacy with cyan (3d velocity), newer ones with magenta (scalar velocity).

TODO: Investigate `Jumppad92` and `Jumppad21_2`, why they pointed down.

### Pipes

Pipe teleports use `PipesystemNew_C` and `PipesystemNewDLC_C` classes.
Example (PipeCap11 and Secret_TeleportPipe1 are the ends of the pipe):

```json
  {
    "Type": "PipesystemNew_C",
    "Name": "PipesystemNew39",
    "Outer": "PersistentLevel",
    "Properties": {
      "OtherPipe": {
        "ObjectName": "Secret_TeleportPipe1"
        ...
          }
        }
      "Pipe": {
        "Outer": "PipeCap11"
        ...
      }
	}
```

"OtherPipe" may be substituted with "otherPipeInOtherLevel", e.g.

```json
    "Type": "PipesystemNewDLC_C",
    "Name": "Area1_FastTravelPipe",
    "Outer": "PersistentLevel",
    "Properties": {
      "otherPipeInOtherLevel": {
        "AssetPathName": "/Game/FirstPersonBP/Maps/DLC2_Complete.DLC2_Complete",
        "SubPathString": "PersistentLevel.PipeToArea1"
      },
    }
```

Some pipes (e.g. "NODE_AddChildActorComponent-1_PipesystemNewDLC_C_CAT_3" do not have "other pipe")
They are initialized in pipe system builders, `PipeSystemBuilder_C` (not supported yet).

### Misc

* TriggerVolume_C - many of them, multi-purpose
* MinecraftBrick_C - exports HitsToBreak, bObsidian. Need to export/support BrickType.
* Lift1_C - vertical lifts
* Coin_C - there's no "coin stash" entity, but there are "LotsOfCoinsX_C" classes with X varying from 5 to 200.

## gentiles.py

Originally "GENERATE SLIPPY MAP TILES" by Jeff Thompson and Dan Davis. I've added jpeg support and 0 scale level support.

* Current version: https://github.com/joric/supraland/blob/main/scripts/gentiles.py

You can use lossless compression for the selected levels, see [viva-games cmd](https://github.com/joric/viva-games/blob/main/scripts/rebuild.cmd).
I personally don't want lossless compression for this map, 5-8 megs is big enough.
I use default pillow jpeg compression level, you can try `im.save(..., quality=95)`.

The base map for Six Inches Under is `DLC2_Complete.umap`, it includes all other submaps internally (look for `LevelTransform` keys).
The base map size is also included in this umap (look for `MapWorldSize`).

Supraland Crash doesn't have a map in resources so it was captured in the game engine ([not by me](https://discord.com/channels/411867412045103104/569634940329787452/1057686207624122388)) in 2048x2048
([raw_image](https://github.com/SupraGamesCommunity/map-slc/blob/11dc702ece83254fe1de1a567c3c3b890147f95d/img/map.jpg)) 
and then upscaled to 8192x8192. It's probably possible to upscale other maps as well, say to 32768x32768 (4x) with something
like [Upscayl](https://upscayl.github.io) but it's quite slow and the size will be 16x (~256 megs for 3 maps).

## References

* https://github.com/joric/supraland
* https://github.com/MinshuG/pyUE4Parse
* https://github.com/MinshuG/pyUE4Parse/issues/9 about outer nodes
* https://github.com/MinshuG/pyUE4Parse/issues/20 about python 3.12
* https://github.com/joric/viva-games
