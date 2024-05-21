This is the list of the original Supraland classes, as used in UE4. Also see [[Scripts]].

### Jumppads

#### Jumppad_C

There are two mechanics, the legacy stuff uses a 3d velocity, the newer ones a direction and velocity. ([discord](https://discord.com/channels/411867412045103104/569634940329787452/1241407899436322876))

* Velocity (Vector) - used if exists, else RelativeVelocity is used. Also apparently needs AllowStomp set to false.
* RelativeVelocity (Scalar) - used when Velocity is not set.
* DisableMovementInAir (Bool) - disables steering. Sets jumppad to blue, if false.
* AllowStomp (Bool) - allows stomping. Sets jumppad to blue, if true.
* AllowTranslocator (Bool)
* CenterActor (Bool) 
* PreviewPathTime (Float) 
* Is Activated? (Bool)

From the game: _Orange jumppads take mid air control from you, blue ones let you steer, jump or stomp._ The first Supraland launchpad right after the village gates is blue because it has AllowStomp=True but it doesn't allow steering.

Jumppads are red by defaul. Apparently, for jumppad to be blue it requires AllowStomp=True or DisableMovementInAir=False.

##### Jumppad details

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

#### TriggerVolume_C

Many of them, multi-purpose

#### MinecraftBrick_C 

Exports HitsToBreak, bObsidian. Need to export/support BrickType.

#### Lift1_C

Vertical lifts

#### Coin_C

There's no "coin stash" entity, but there are "LotsOfCoinsX_C" classes with X varying from 5 to 200.
