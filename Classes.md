This is the list of the original Supraland classes from UE4 data files. Also see [[Scripts]].

## Jumppads

### Jumppad_C

Property             | Type    | Description
---------------------|:-------:|------------
Velocity             | vector3 | 3d velocity. Overrides "RelativeVelocity" (apparently only when AllowStomp=true).
RelativeVelocity     | float   | Scalar velocity, always presents. Used for newer pads that don't have 3d velocity.
RelativeVelocity?    | bool    | Usually false if set. Some pads don't have this flag and still use 3d velocity.
DisableMovementInAir | bool    | Disables steering. Sets jumppad to blue, if false.
AllowStomp           | bool    | Allows stomping at start (also in mid-air, to drop down). Sets jumppad to blue if true.
AllowTranslocator    | bool    | Whether its possible to throw a translocator ball
CenterActor          | bool    | Center the projectile for precision
PreviewPath          | bool    | Path preview (UE editor stuff)
PreviewPathTime      | float   | Time for PreviewPath in seconds
Is Activated?        | bool    | If activated (for initially disabled launchpads)

Historically there are a few types, the legacy stuff uses a 3d velocity, the newer ones a direction and velocity ([discord](https://discord.com/channels/411867412045103104/569634940329787452/1241407899436322876)).

#### Red and blue jumppads

From the game: _Orange jumppads take mid air control from you, blue ones let you steer, jump or stomp._ 

Jumppads are red by default. Apparently, either AllowStomp=True or DisableMovementInAir=False (or both) turn jumppad blue.

The first Supraland launchpad right after the village gates is blue because it has AllowStomp=True but it doesn't allow steering. 

#### Jumppad target

There is no target.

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

It's impossible to guess where the projectile lands without a collision geometry. Latest [[Scripts]] collect marker locations in a KDTree for an improvised heightmap and use 3 points closest to a moving projectile as a collision plane to calculate z-coordinate of the fall.

Mass doesn't affect the trajectory, but g (~9.8) needs altering, probably because of the [crazy scaling](https://discord.com/channels/411867412045103104/569634940329787452/1009919437681459271) (the player is 0.2mm or so and the huge kid is like 20cm). Something like g * 95 works.

Example:

```json
  {
    "Type": "Jumppad_C",
    "Name": "Jumppad96",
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

This is red one and blue one accordingly:

```json
   "name": "Jumppad79",
      "Velocity": {
        "X": 0.0,
        "Y": 0.0,
        "Z": 1650.0
      },
      "RelativeVelocity": 1000.0,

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
```

More examples, the choice of vector and scalar is looked up in the Supraland community map (it shows jump targets).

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

For now it seems that the only property reliably indicating legacy pad is `AllowStomp` (3d Velocity is never ignored if it's set).

## Pipes

Pipe teleports use `PipesystemNew_C` and `PipesystemNewDLC_C` classes.

### PipesystemNew_C

Example (PipeCap11 and Secret_TeleportPipe1 are the ends of the pipe):

```json
  {
    "Type": "PipesystemNew_C",
    "Name": "PipesystemNew39",
    "Outer": "PersistentLevel",
    "Properties": {
      "OtherPipe": {
        "ObjectName": "Secret_TeleportPipe1"
          }
        }
      "Pipe": {
        "Outer": "PipeCap11"
      }
    }
```

### PipesystemNewDLC_C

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

### PipeSystemBuilder_C

Some pipes (e.g. "NODE_AddChildActorComponent-1_PipesystemNewDLC_C_CAT_3" do not have "other pipe")
They are initialized in pipe system builders, `PipeSystemBuilder_C` (not supported yet).

## Misc

### PlayerMapActor_C

Since SIU, there are MapWorld* nodes to store world size.

```json
    "Type": "PlayerMapActor_C",
    "Name": "PlayerMapActor_2",
      "MapWorldCenter": {
        "X": 0.0,
        "Y": -19000.0,
        "Z": 10000.0
      },
      "MapWorldSize": 147456.0,
      "MapWorldUpperLeft": {
        "X": -73728.0,
        "Y": -92728.0,
        "Z": 10000.0
      },
      "MapWorldLowerRight": {
        "X": 73728.0,
        "Y": 54728.0,
        "Z": 10000.0
      },
      "CaptureHeight": 30000.0,
```

Here it is for all three games. I am not sure where I got data for maps before SIU (probably from the community maps, as "Map.json" and "Crash.json" don't have them). If know the origin of those numbers, let me know.

```json
  "sl": {
      "MapWorldCenter": { "X": 13000.0, "Y": -2000.0, "Z": 0.0 },
      "MapWorldSize": 175000.0,
      "MapWorldUpperLeft": { "X": -74500.0, "Y": -89500.0, "Z": 0.0 },
      "MapWorldLowerRight": { "X": 100500.0, "Y": 85500.0, "Z": 0.0 },
  },
  "slc" : {
      "MapWorldCenter": { "X": 25991.0, "Y": -16.0, "Z": 0.0  },
      "MapWorldSize": 90112.0,
      "MapWorldUpperLeft": { "X": -19065.0, "Y": -45040.0, "Z": 0.0 },
      "MapWorldLowerRight": { "X": 71047.0, "Y": 45072.0, "Z": 0.0 },
  },
  "siu": {
      title: 'Supraland Six Inches Under',
      "MapWorldCenter": { "X": 0.0, "Y": -19000.0, "Z": 10000.0 },
      "MapWorldSize": 147456.0,
      "MapWorldUpperLeft": { "X": -73728.0, "Y": -92728.0, "Z": 10000.0 },
      "MapWorldLowerRight": { "X": 73728.0, "Y": 54728.0, "Z": 10000.0 },
   },
```

SIU introduces areas (levels), each area has its own world matrix. you have to transform objects accordingly. Properties for all STU areas (i.e. names/transforms) are stored in the base area, DLC2_Complete, in the LevelStreamingAlwaysLoaded nodes.

```json
  {
    "Type": "LevelStreamingAlwaysLoaded",
    "Name": "LevelStreamingAlwaysLoaded_0",
    "Outer": "DLC2_Complete",
    "Properties": {
      "WorldAsset": {
        "AssetPathName": "/Game/FirstPersonBP/Maps/DLC2_Area0_Below.DLC2_Area0_Below",
        "SubPathString": ""
      },
      "LevelTransform": {
        "Rotation": {
          "X": -0.0,
          "Y": 0.0,
          "Z": -0.9238795638084412,
          "W": 0.38268327713012695
        },
        "Translation": {
          "X": 32500.0,
          "Y": -5100.0,
          "Z": 23000.0
        }
      },
      "LevelColor": {
        "R": 1.0,
        "G": 0.5940962433815002,
        "B": 0.2023780345916748,
        "A": 1.0
      }
    }
  },
  {
    "Type": "LevelStreamingAlwaysLoaded",
    "Name": "LevelStreamingAlwaysLoaded_2",
    "Outer": "DLC2_Complete",
    "Properties": {
      "WorldAsset": {
        "AssetPathName": "/Game/FirstPersonBP/Maps/DLC2_FinalBoss.DLC2_FinalBoss",
        "SubPathString": ""
      },
      "LevelTransform": {
        "Rotation": {
          "X": 0.0,
          "Y": 0.0,
          "Z": 0.976296067237854,
          "W": -0.21643954515457153
        },
        "Translation": {
          "X": -10600.0,
          "Y": -29900.0,
          "Z": 565.0
        }
      },
      "LevelColor": {
        "R": 1.0,
        "G": 0.1352529525756836,
        "B": 0.13193708658218384,
        "A": 1.0
      }
    }
  },
```

### TriggerVolume_C

Many of them, multi-purpose

### MinecraftBrick_C 

Property | Type | Description
--|--|--
HitsToBreak | int | How many hits to break
bObsidian | bool | If obsidian
BrickType | enum | Brick type, EMinecraftBrickType::NewEnumeratorXX

### Lift1_C

Vertical lifts

### Chest_C

Property | Type | Description
--|--|--
Coins | int | How many coins to hold
Spawnthing | object | ObjectName property (string) of the object contains spawn class

### Coin_C

Property | Type | Description
--|--|--
Value | int | Starting from SIU, probably means coin value
bDoesntRotate | bool | Animation

### LotsOfCoinsX_C

There's no "coin stash" entity, but there are "LotsOfCoinsX_C" classes with X varying from 5 to 200.

### BP_Buy*_C

Various BP_Buy*_C classes, used as shop items. Have Cost and PriceType properties.

Property | Type | Description
--|--|--
Cost | int | Cost
PriceType | enum | EPriceType::NewEnumerator5 - scrap, EPriceType::NewEnumerator6 - bones


