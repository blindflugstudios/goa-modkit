# Desert Rat markings

An airplane skin for the Spitfire that brings its own roundels, fin flash, nose art, squadron code, airplane letter and serial number. It shows the two ways a skin controls the markings the game draws on an airplane:

- **`MarkingImages`** swaps the picture of a marking (the roundel, the nose art and so on) for an image of your own.
- **`SquadronCode`, `PlaneLetter` and `SerialNumber`** replace the texts the game would make up for each airplane with fixed ones.

## Installing

Copy this folder into your `Mods/` folder, switch the mod on in **Main menu → Mods** and load a save. The skin **Desert Rat** is in the Spitfire's skin selection. Paint a Spitfire with it (the **Paint Airplane** task) to see the markings.

## What is in it

```text
config.json                          the mod's id and name
Airplanes/
  config.json                        declares the skin "DesertRat" on the "spitfire"
  DesertRat_BaseMap_1001.png         the paint (a flat sand colour, see below)
  desert_roundel.png                 the roundel on the fuselage
  desert_wing.png                    the roundel on top of the wing
  desert_underwing.png               the roundel under the wing
  desert_flash.png                   the fin flash
  shark_mouth.png                    the nose art
```

## How it works

- Each entry of `MarkingImages` names a marking (`Fuselage`, `Nose`, `Wing`, `UnderWing`, `FinFlash`) and the picture file for it. The pictures lie next to `config.json`; the game finds them by file name, in any subfolder of `Airplanes/`.
- The pictures are PNGs with a transparent background, so only the shape shows on the airplane. A JPEG works too, but has no transparency and shows as a solid rectangle. The edge of a shape is cut where the picture is half transparent, so keep edges sharp or slightly soft; a very faint glow disappears.
- Every picture is drawn whole, at the size and place the airplane gives that marking. So draw it with the shape of the built-in one: round for the roundels, square for the nose art. The nose art shows the same on both sides of the airplane. The fin flash has its left edge towards the nose.
- A marking you leave out keeps the game's own picture.
- `SquadronCode` (`XR`) and `PlaneLetter` (`Q`) are the two halves of a designation like `XR-Q`; `SerialNumber` is `P7350`. Each one that is in the file replaces the game's text, on both sides, for every airplane painted in this skin. A text you leave out stays the game's own, and `""` shows nothing. Use capital letters and digits: the game's lettering has no others.
- To drop a marking altogether, say because the paint already shows it, list it in `HiddenMarkings` (see the Airplane skins page).

## About the paint

`DesertRat_BaseMap_1001.png` is a flat sand colour, a stand-in so the example works. A real skin is painted on the Spitfire's UV layout; see the Airplane skins page of the docs.

## Not tested in the game yet

Built and checked by hand against the docs; not yet loaded in the game. Load it, paint a Spitfire and look at the roundels, the nose and the code.
