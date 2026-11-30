# Hidden and mixed markings

**Features shown: `HiddenMarkings` together with `MarkingImages` and the fixed texts.** Two Kittyhawk skins, one that mixes all three ways of controlling the markings and one that has none at all.

## Installing

Copy this folder into your `Mods/` folder, switch the mod on in **Main menu → Mods** and load a save. Paint a Kittyhawk in either skin.

## What is in it

```text
config.json                          the mod's id and name
Airplanes/
  config.json                        two skins on the "kittyhawk"
  StarAndBars_BaseMap_1001.png       paint of the first skin (a flat blue, a stand-in)
  Plain_BaseMap_1001.png             paint of the second skin (a flat sand colour, a stand-in)
  star_fuselage.png                  a white star for the fuselage
```

## What to look at

- **Star and Bars** hides the wing roundels, the fin flash and the nose art with `HiddenMarkings`, swaps the fuselage roundel for the star with `MarkingImages`, and shows the fixed squadron code `US`. The plane letter and the serial number stay the game's own.
- **Plain** lists every marking in `HiddenMarkings`, so the airplane carries no decals at all: the eight names are `LeftText`, `Fuselage`, `RightText`, `Nose`, `Wing`, `UnderWing`, `FinFlash` and `SerialNumber`. Use this when your texture paints all of them.
- A hidden marking stays hidden even if the skin gives a picture or a text for it. `HiddenMarkings` wins.
- Hiding works on both sides of the airplane together.

## Not tested in the game yet

Built and checked by hand against the docs; not yet loaded in the game.
