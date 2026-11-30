# Shark Nose marking images

**Feature shown: `MarkingImages`.** A Kittyhawk skin that swaps the picture of all five image markings for its own: the fuselage roundel, the roundels on top of and under the wing, the fin flash and the nose art. The squadron code, letter and serial number stay the game's own.

## Installing

Copy this folder into your `Mods/` folder, switch the mod on in **Main menu → Mods** and load a save. Paint a Kittyhawk in the **Shark Nose** skin.

## What is in it

```text
config.json                       the mod's id and name
Airplanes/
  config.json                     the skin "SharkNose" on the "kittyhawk", with its MarkingImages
  SharkNose_BaseMap_1001.png      the paint (a flat grey-green, a stand-in)
  shark_roundel.png               Fuselage: blue, white and red roundel
  shark_wing.png                  Wing
  shark_underwing.png             UnderWing
  shark_flash.png                 FinFlash: red, white and blue bands, left edge towards the nose
  shark_mouth.png                 Nose: a grinning mouth with teeth
```

## What to look at

- Each `MarkingImages` entry is `"<marking>": "<file>"`. The files lie next to `config.json`; the game finds them by name.
- All pictures are PNGs with a transparent background, so only the shapes show on the airplane.
- Roundels are round and the nose art is square, like the built-in markings, because every picture is drawn whole at the size the airplane gives that marking.
- The nose art shows only on an airplane whose markings have a nose point, today the Kittyhawk. On the Spitfire and the others, a `Nose` picture is accepted but nothing is drawn, so this example uses the Kittyhawk.
- A marking you leave out keeps the game's own picture. Delete the `Nose` line to see the difference.

## Not tested in the game yet

Built and checked by hand against the docs; not yet loaded in the game.
