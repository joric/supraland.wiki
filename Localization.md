## String table

Before implementing a text search, we need a string table for the items. It is in localization folder, can be extracted with [FModel](https://github.com/4sval/FModel). String have hashes and sorted alphabetically. Example data: (`Supraland/Content/Localization/Game/en/Game.json`):

```json
{
  "": {
    "B24F0E5044975DE4E498E4949A8B85D7": "Hmph! You're a resourceful one. Now scram!",
    "A0C635784B282CA2F8CEB4A69D546723": "Hold and Release to attach beam to surface",
    "41D92EB44FF35FE3BF9D119BCFC15B7B": "Hold to project",
    "C970E3F84876734231CB2380B6C98467": "Hold to project",
    "DA865FFA41B789D5BBB775BE6122B2DA": "Hold to scan for suitable surfaces",
    "4E2D753A45BD0DE6B91338A868C4EE82": "Holy Gun",
    "A4EEA0994A47894991E031B148C7DDFD": "Holy Gun",
    "728A3CFA4C013A24881DC3849D321415": "Holy Sword",
    "DFFC8061460EEDD467DD87AFA17989B6": "Holy Sword",
    "66633FC5473999C260CD3595BEF98BAB": "Honey, do you have something to shoot that thing above me?",
  }
}
```

From the [UE documentation](https://allcorrectgames.com/insights/game-localization-in-unity-and-unreal-engine):

_An FText object is then created for each UI text element. This isn’t just a string of text: it has a special structure that allows you to change cultures on the fly. When an FText object is created and the Localizable parameter is set to Yes (as it is by default), the text element is assigned a key that looks like this: «9567B129548DD2468752BA0F5». This key allows the text element to be identified during localization._

Probably can be partially automated with scripting, some objects have text entries, e.g.

```json
  {
    "Type": "DeadHero_C",
    "Name": "DeadHero2Austin",
    "Properties" : {
      "Name of Souvenir": {
        "Namespace": "",
        "Key": "ADAD6E46431FCFF06C3B429C195BAA88",
        "SourceString": "Spy glasses"
      }
   }
```
Has its own string table entry:

```json
"ADAD6E46431FCFF06C3B429C195BAA88": "Spy glasses",
```

But most of the upgrade items don't have a reference to a string table, it's not in the level data, probably in blueprints.

E.g. `Supraland/Content/Blueprints/Levelobjects/BuySwordHoly2.uasset`:

```json
  {
    "Type": "TextRenderComponent",
    "Name": "Name2_GEN_VARIABLE",
    "Outer": "BuySwordHoly2_C",
    "Class": "UScriptClass'TextRenderComponent'",
    "Properties": {
      "Text": {
        "Namespace": "",
        "Key": "728A3CFA4C013A24881DC3849D321415",
        "SourceString": "Holy Sword",
        "LocalizedString": "Holy Sword"
      },
      "HorizontalAlignment": "EHTA_Center",
      "WorldSize": 22.0,
      "RelativeLocation": {
        "X": -7.208509E-05,
        "Y": -0.00022804737,
        "Z": 77.818115
      },
      "RelativeRotation": {
        "Pitch": 0.0,
        "Yaw": 179.99864,
        "Roll": 0.0
      }
    }
  },
```

Also not all items have names, e.g. `EnemySpawn1_C` (wooden grave) has no name, there's no "Wooden grave" string, only "Destroy Wooden Graves" and "You can now destroy wooden graves and prevent enemy respawning from these." for the "Holy Sword". Repeated entries are probably for different kinds of weapons, e.g. there are two holy swords, `BuySwordHoly1_C` and `BuySwordHoly2_C`.

## References

* https://github.com/4sval/FModel
* https://allcorrectgames.com/insights/game-localization-in-unity-and-unreal-engine