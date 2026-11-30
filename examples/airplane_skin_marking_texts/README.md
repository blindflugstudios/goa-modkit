# Fixed code and serial markings

**Feature shown: `SquadronCode`, `PlaneLetter` and `SerialNumber`.** Two Hurricane skins that show texts of their own instead of the ones the game makes up for each airplane.

## Installing

Copy this folder into your `Mods/` folder, switch the mod on in **Main menu → Mods** and load a save. Paint a Hurricane in either skin.

## What is in it

```text
config.json                          the mod's id and name
Airplanes/
  config.json                        two skins on the "hurricane"
  Squadron303_BaseMap_1001.png       paint of the first skin (a flat dark green, a stand-in)
  NoSerial_BaseMap_1001.png          paint of the second skin (a flat grey, a stand-in)
```

## What to look at

- **303 Squadron** sets all three keys. Every airplane in this skin shows `RF`, `J` and `V6777`, however the game names it in the menus. A designation is two halves, `RF-J`: `SquadronCode` is the half before the `-` and `PlaneLetter` the half after it.
- **No Serial Number** sets only `SerialNumber`, to an empty text. The serial number is gone, while the squadron code and letter stay the game's own, different on each airplane. A key you leave out keeps the game's text; `""` shows nothing.
- Only what is drawn on the airplane changes. The designation and serial number in the menus and in the save stay the game's.
- Use capital letters and digits: the game's lettering has no others.

## Not tested in the game yet

Built and checked by hand against the docs; not yet loaded in the game.
