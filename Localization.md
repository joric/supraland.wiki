Before implementing a text search, we need a string table for the items. It is in localization folder, can be extracted with [FModel](https://github.com/4sval/FModel). Example data: (`Supraland/Content/Localization/Game/en/Game.json`):

```json
{
  "": {
    "0935FCD14D9DEF19E3E7A39450D416E9": "Destroy Stone Graves",
    "D832A161437C949958F80AB1CB5E2482": "Destroy Wooden Graves",
    "C3341A684DFA91BDF79F51AEC157F8E0": "Destroy the sea of skulls!",
    "2DA0AF46457DD5CC7C392A9CA03DFB36": "Destroyed Spawn Points: ",
    "D293A2F7472F57B0B2695392A566CBA9": "Detector",
    "AD93C117489A6BE449CFF691E7362427": "Detects chests now in a radius of up to 100m",
    "038A6BDF4DD5B505FEC60FB9C4DAC750": "Diamond Pickaxe",
    "18C0A36A4706E277A164549699EE9946": "Diamond Pickaxe",
  }
}
```

Probably can be automated with scripting, but I do not know how to link level data and resources automatically, hash search doesn't find anything.

Also not all items have names, e.g. `EnemySpawn1_C` (wooden grave) has no name, there's no "Wooden grave" string, only "Destroy Wooden Graves" and "You can now destroy wooden graves and prevent enemy respawning from these." (for the "Holy Sword", `BuySwordHoly2_C`).