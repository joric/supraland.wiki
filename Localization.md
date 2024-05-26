Before implementing a text search, we need a string table for the items. It is in localization folder, can be extracted with [FModel](https://github.com/4sval/FModel). Example data: (Supraland/Content/Localization/Game/en/Game.json):

```json
{
  "": {
    "C3F51C364BA4EB24648FB2B32EDA3A04": " Coins",
    "70B901A34062360AEBF53086AC1002DB": " I bought all this survival gear with that gold you gave me, and got into this rootin'-tootin' bunker! Where you been? ",
    "1299C9DC495D01E453F5FCA64ED289B7": " Sorry, gate's locked. Under construction. Someone had to install a gold brick up there.",
    "014D71CA46BC201A0CDDCB923CEB94E0": " Take this ability, it might help you unlock their secrets...",
    "3FD346DF4E141DBABAF88CA82E0CAD70": " We're looking into it, sir. Mark my words!",
    // ...
}
```

Probably can be automated with scripting, but I do not know how to link level data and resources automatically, hash search doesn't find anything.

Also not all items have names, e.g. EnemySpawn1_C (wooden grave) has no name, there's no "Wooden grave" string, only "Destroy Wooden Graves" and "You can now destroy wooden graves and prevent enemy respawning from these." for BuySwordHoly2_C.