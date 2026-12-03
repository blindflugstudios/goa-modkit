# Airplane skins

A skin is a new paint scheme for an airplane the game already has. The model stays exactly the same; your mod only brings new pictures that are painted onto it. So you paint on the airplane's existing UV layout (the flat map that says which part of the picture lands where on the model), the same one the built-in skins use. A whole new airplane type with its own model is not a skin: see [New airplanes](new-airplanes.md).

A mod skin behaves like a built-in one:

- It shows up in every skin selection next to the built-in skins: the airplane's own panel, the fleet's default and randomize settings, and the ordering window.
- It is unlocked from the start.
- It is put on an airplane with the **Paint Airplane** task, like any other skin.
- It is part of the pool the randomize setting picks from.

!!! tip "Example files"
    Example files for airplane skins are in the [example folder on Google Drive](https://drive.google.com/open?id=15fkBMoUdIB0wkL8wjuqEwflo2xZqbXni&usp=drive_fs). Use them as a reference for how your own files should look.

## Quick start

1. Make a mod folder with an `Airplanes/` folder inside:

    ```text
    Mods/
      my_mod/
        Airplanes/
          config.json
          DesertRat_BaseMap_1001.png
    ```

2. Put this into `Airplanes/config.json`:

    ```json
    {
      "Skins": {
        "DesertRat": {
          "Airplane": "spitfire"
        }
      }
    }
    ```

3. Paint `DesertRat_BaseMap_1001.png` on the Spitfire's UV layout and save it as PNG.
4. Open **Main menu → Mods** and press **Refresh** so the game finds the new mod folder, make sure **my_mod** is switched on, then load a save.

The skin **DesertRat** is now in the Spitfire's skin selection.

## The `Airplanes/` folder

Everything for your skins lives in the mod's `Airplanes/` folder:

```text
Mods/
  my_mod/
    Airplanes/
      config.json                   required - which skins the folder adds
      DesertRat_BaseMap_1001.png    required - base colour, tile 1001
      DesertRat_BaseMap_1002.png    optional - base colour, tile 1002
      DesertRat_Specular_1001.png   optional - specular colour, tile 1001
      DesertRat_Specular_1002.png   optional - specular colour, tile 1002
      DesertRat.thumbnail.png       optional - the skin's icon in the menus
```

- PNGs may sit in subfolders of `Airplanes/`, so you can sort them however you like. The game knows a file by its name alone.
- Capitalisation in file names does not matter: `desertrat_basemap_1001.png` is found as well.
- Only the `config.json` directly inside `Airplanes/` is read. A `config.json` in a subfolder is not.
- Any other file type is ignored, with a warning in the [log](../start/troubleshooting.md#find-the-playerlog).

## `config.json`

`config.json` lists your skins under `Skins`. Each skin gets an entry, keyed by its **skin id**. The skin id also names the skin's textures and its thumbnail.

```json
{
  "Skins": {
    "DesertRat": {
      "Airplane": "spitfire",
      "Name": "Desert Rat",
      "BaseSkin": "Supermarine-Spitfire_MK09_Day-Fighter_Toon-UDIM"
    }
  }
}
```

| Key | Required | What it does |
|---|---|---|
| `Skins` | yes | One entry per skin. The key of each entry is the skin id (here `DesertRat`). |
| `Airplane` | yes | The airplane the skin is painted on. An id from [Airplane ids](#airplane-ids). |
| `Name` | no | The name the skin selection shows. It is one text for all languages. Without it, the skin id is shown. |
| `BaseSkin` | no | The built-in skin your skin starts from. Its material is copied, and every texture your mod does not ship stays that skin's. Without it, the airplane's first skin is used (see [Airplane ids](#airplane-ids)). |
| `HiddenMarkings` | no | The markings the game should not draw on your skin, because your texture already paints them. See [Hiding the game's markings](#hiding-the-games-markings). Without it, every marking is shown. |
| `MarkingImages` | no | Pictures of your own for the roundels, the nose art and the fin flash. See [Your own marking images](#your-own-marking-images). |
| `MarkingTextColor`, `PlaneLetterColor` | no | The colour of the squadron code and letter, and of the letter alone, e.g. `"#101010"`. See [Text colour](#text-colour). Without them, the colour of the airplane the skin is painted on. |
| `Designation` | no | The designation every airplane painted in this skin gets, made up (`"#-"` for a number ahead of the cross) or fixed (`"1-"`). See [The skin's designation](#the-skins-designation). Without it, the airplane keeps the designation of its type. |
| `SquadronCode`, `PlaneLetter`, `SerialNumber` | no | Fixed texts to show instead of the squadron code, airplane letter and serial number the game makes up. See [Your own squadron code, letter and serial number](#your-own-squadron-code-letter-and-serial-number). |

!!! warning
    Keep the file valid JSON: no comments, no trailing commas.

### Hiding the game's markings

The game draws markings on every airplane: the squadron code and the airplane's letter beside the roundel, the serial number, the roundels and the fin flash. The code, letter and serial number are made up by the game for each airplane. If your texture already paints its own squadron code, for example, both would show. List the markings your texture paints in `HiddenMarkings`, and the game leaves them out on both sides of the airplane:

```json
{
  "Skins": {
    "Squadron92": {
      "Airplane": "spitfire",
      "Name": "92 Squadron",
      "HiddenMarkings": ["LeftText", "RightText", "SerialNumber"]
    }
  }
}
```

| Marking | What it is |
|---|---|
| `LeftText` | The squadron code, the part of the designation before the `-` (`U5` of `U5-G`). |
| `Fuselage` | The roundel on the fuselage. |
| `RightText` | The airplane's own letter, the part of the designation after the `-` (`G` of `U5-G`). |
| `Nose` | The nose art some built-in skins carry. |
| `Wing` | The roundel on top of the wing. |
| `UnderWing` | The roundel under the wing. |
| `FinFlash` | The fin flash on the tail fin. |
| `SerialNumber` | The airplane's serial number, e.g. `PT255`. |

Every name hides that marking on both sides of the airplane, port and starboard together; one side cannot be hidden alone. Upper and lower case do not matter. A name that is not in this list is skipped, with a warning in the [log](../start/troubleshooting.md#find-the-playerlog). A [new airplane](new-airplanes.md) takes the same key in its `Airplanes` entry, for the skins in its own folder; it takes `MarkingImages`, `SquadronCode`, `PlaneLetter` and `SerialNumber` there too.

### Your own marking images

The game draws the roundels, the nose art and the fin flash as decals on the airplane, not as part of your texture. A skin can swap the picture of each of these for an image of its own with `MarkingImages`. Each entry names a marking and the picture file for it:

```json
{
  "Skins": {
    "DesertRat": {
      "Airplane": "spitfire",
      "MarkingImages": {
        "Fuselage": "desert_roundel.png",
        "Wing": "desert_roundel.png",
        "UnderWing": "desert_roundel_under.png",
        "FinFlash": "desert_flash.png",
        "Nose": "shark_mouth.png"
      }
    }
  }
}
```

| Marking | What it replaces |
|---|---|
| `Fuselage` | The roundel on the fuselage. |
| `Nose` | The nose art, on both sides. |
| `Wing` | The roundel on top of the wing. |
| `UnderWing` | The roundel under the wing. |
| `FinFlash` | The fin flash on the tail fin. The picture's left edge points towards the nose. |

- The picture lies in the `Airplanes/` folder like your textures, in a subfolder if you like. The game finds it by its file name alone, capitalisation does not matter, and one file may serve several markings. For a [new airplane](new-airplanes.md) it lies in the airplane's own folder.
- Use a PNG with a transparent background: only the shape shows on the airplane. A JPEG has no transparency and shows as a solid rectangle. The edge of a shape is cut where the picture is half transparent, so a very faint glow disappears and a soft edge turns sharp.
- The picture is drawn whole, at the size and place the airplane gives that marking, so draw it with the shape of the built-in one: round for the roundels, square for the nose art. The same limits as for textures apply (4096 × 4096 pixels, 10 MB).
- A marking you leave out keeps the game's own picture. If your texture paints it instead, hide it with `HiddenMarkings`.
- `Nose` shows only on an airplane whose markings have a nose point, and today that is the Kittyhawk. On the other airplanes a `Nose` picture is accepted but nothing is drawn.
- Only these five markings take a picture. The squadron code, the airplane's letter and the serial number are text: see the next section.
- A name that is not one of the five, or a file the folder does not hold, is skipped with a warning in the [log](../start/troubleshooting.md#find-the-playerlog), and the game's own picture stays.

### Your own squadron code, letter and serial number

The game makes up a squadron code, an airplane letter and a serial number for every airplane. A skin can show texts of its own instead:

```json
{
  "Skins": {
    "DesertRat": {
      "Airplane": "spitfire",
      "SquadronCode": "XR",
      "PlaneLetter": "Q",
      "SerialNumber": "P7350"
    }
  }
}
```

| Key | What it replaces |
|---|---|
| `SquadronCode` | The squadron code, the part of the designation before the `-` (`XR` of `XR-Q`). |
| `PlaneLetter` | The airplane's own letter, the part after the `-` (`Q` of `XR-Q`). |
| `SerialNumber` | The serial number, e.g. `P7350`. |

Each key that is in the file replaces the game's text on both sides, for every airplane painted in this skin. A key you leave out keeps the game's own text, and `""` shows nothing. A text of yours shows even on an airplane that has no code or letter of its own, but not when `HiddenMarkings` hides that marking. Only what is drawn on the airplane changes: the designation and the serial number the game gives the airplane stay as they are in the menus and in the save. To change the designation itself, and have the game make up a number or letters for each airplane, use [`Designation`](#the-skins-designation). Use capital letters and digits: the game's lettering has no others, and a character it lacks is left out.

### Text colour

The squadron code and the letter take the text colour of the airplane your skin is painted on, or that your new airplane is based on: Sky on a Spitfire. On a pale airplane that is hard to read. Set your own colour as a hex colour, the way image programs write it (`#` and six digits for red, green and blue):

```json
{
  "Skins": {
    "JG26_Yellow": {
      "Airplane": "Bf109",
      "MarkingTextColor": "#101010",
      "PlaneLetterColor": "#E8C800"
    }
  }
}
```

| Key | What it colours |
|---|---|
| `MarkingTextColor` | The squadron code and the letter. |
| `PlaneLetterColor` | The letter only, e.g. in the squadron colour, as on German codes. Without it, the letter takes `MarkingTextColor`. |

A key you leave out keeps the game's colour. A value that is no colour is skipped, with a warning in the [log](#checking-the-log). The serial number keeps its own colour. A [new airplane](new-airplanes.md) takes both keys in its `Airplanes` entry too, for the skins in its own folder. A skin you add under `Skins` for a new airplane does not take that airplane's colours: give it `MarkingTextColor` and `PlaneLetterColor` of its own.

### The skin's designation

Some skins paint their own designation, for example a German fighter's number ahead of the cross. `Designation` gives every airplane painted in the skin a designation that fits, in the menus, the crew window and the save as well as on the fuselage:

```json
{
  "Skins": {
    "JG26_Yellow": {
      "Airplane": "Bf109",
      "Designation": "#-",
      "HiddenMarkings": ["LeftText", "RightText"]
    },
    "KG55_Bomber": {
      "Airplane": "Bf109",
      "Designation": "G1-?K"
    },
    "Galland": {
      "Airplane": "Bf109",
      "Designation": "1-"
    }
  }
}
```

It works like the `Designation` of a [new airplane](new-airplanes.md#designation): `#` becomes a number, `?` a letter, and every other character stays as you wrote it. `"#-"` gives `1-`, `2-`, `3-` ...; `"G1-?K"` gives `G1-AK`, `G1-BK` ...; a designation without `#` or `?`, like `"1-"`, is used exactly as written, for every airplane in the skin.

- The airplane gets the designation when it is painted in the skin, or when it arrives already wearing it. Its designation changes only when the old one does not fit the skin's: painting a `"#-"` airplane in another `"#-"` skin keeps its number.
- Painting it in a skin without `Designation` gives it back the designation of its airplane type.
- Airplanes in a save keep the designation they had; changing `Designation` later only affects airplanes painted after that.
- When your texture paints the code and number itself, add `"HiddenMarkings": ["LeftText", "RightText"]` so the game does not draw its own on top. Without it, the game draws the designation as decals.

### When a skin is skipped

A skin is left out, with a warning in the [log](../start/troubleshooting.md#find-the-playerlog), when:

- it names no `Airplane`,
- the `Airplane` it names does not exist,
- the folder has no `<skinId>_BaseMap_1001.png`.

## Textures

The texture names follow the naming of the game's own art, with your skin id in front. Bigger airplanes spread their paint over several pictures, called tiles, numbered 1001, 1002 and 1003.

| File | What it paints |
|---|---|
| `<skinId>_BaseMap_1001.png` | Base colour of tile 1001 (UVs with U from 0 to 1). **Required.** |
| `<skinId>_BaseMap_1002.png`, `<skinId>_BaseMap_1003.png` | Base colour of tile 1002 (U from 1 to 2) and tile 1003 (U from 2). |
| `<skinId>_Specular_1001.png`, `<skinId>_Specular_1002.png`, `<skinId>_Specular_1003.png` | Specular colour (the shine) of each tile. |

- Only the base colour of tile 1001 is required.
- A tile you leave out keeps the texture of the base skin. So you can repaint just part of an airplane.
- A tile the base skin's material has no slot for is ignored.
- A texture may be at most 4096 × 4096 pixels and 10 MB, the same limits as for object art (see [Objects and models](objects.md)). A file over the limit is not scaled down; it is skipped with a warning in the [log](../start/troubleshooting.md#find-the-playerlog).

### Thumbnail

`<skinId>.thumbnail.png` is the icon the skin selection shows for your skin, at most 512 × 512 pixels and 10 MB. It is optional: without one, the base skin's icon is shown.

## Airplane ids

Use these ids for `Airplane`. The second column is the airplane's first skin, which is used when you leave out `BaseSkin`.

| `Airplane` | First (default) skin |
|---|---|
| `b17raf` | `b17raf_Boeing-B17_MK02_Temperate-Sea_Toon-UDIM` |
| `beaufighter` | `Bristol-Beaufighter_MK01_Temperate-Land_Toon-Opaque` |
| `blenheim` | `Bristol-Blenheim_MK04_Temperate-Land_Toon-Opaque` |
| `defiant` | `BoultonPaul-Defiant_MK01_Night_Toon-Opaque` |
| `flamingo` | `DeHavilland-Flamingo_MK01_Temperate-Land_Toon-Opaque` |
| `gladiator` | `Gloster-Gladiator_MK01_Temperate-Land_Toon-UDIM` |
| `hampden` | `HandleyPage-Hampden_MK01_Night_Toon-Opaque` |
| `hurricane` | `Hawker-Hurricane_MK02_Day-Fighter_Toon-UDIM` |
| `kittyhawk` | `Curtiss-P40_E_Desert-Scheme_Toon-Opaque` |
| `lancaster` | `Avro-Lancaster_MK01_Night_Toon-UDIM` |
| `lysander` | `Westland-Lysander_MK03_Night_Toon-UDIM` |
| `meteor` | `Gloster-Meteor_MK03_Day-Fighter_Toon-Opaque` |
| `mosquito` | `DeHavilland-Mosquito_BMK04_Day-Fighter_Toon-UDIM` |
| `mustangmk1` | `mustangmk1_NorthAmerican-Mustang_MK01_Day-Fighter_Toon-UDIM` |
| `spitfire` | `Supermarine-Spitfire_MK09_Day-Fighter_Toon-UDIM` |
| `stirling` | `Short-Stirling_MK01_Night_Toon-UDIM` |
| `tempest` | `Hawker-Tempest_MK05_Day-Fighter_Toon-UDIM` |
| `typhoon` | `Hawker-Typhoon_MK01B_Day-Fighter_Toon-UDIM` |
| `vampire` | `DeHavilland-Vampire_MK01_Day-Fighter_Toon-Opaque` |

## Saves and disabled mods

The game saves a mod skin under the id `mod_<modId>_<skinId>`, in lower case. Your `DesertRat` in the mod `my_mod` is saved as `mod_my_mod_desertrat`. Because the mod id is part of it, two mods never clash, and your skin id needs no prefix of its own.

- When a save names a skin whose mod is no longer switched on, the airplane falls back to its first skin, and the skin disappears from the fleet's default and randomize settings.
- Scenes that show an airplane away from your base, the scramble interception and crash sites, show the airplane's built-in look. That is the same for the built-in skins.

## Seeing your changes

Skins are read each time a level is loaded. No restart is needed.

| You changed... | To see it |
|---|---|
| A skin PNG or `Airplanes/config.json` in a mod the game already knows | Load a level (loading a save is enough). |
| A new mod folder, or an `Airplanes/` folder that was empty when the game started | Press **Refresh** in the Mods window, then load a level. |

More on the test loop in [Testing and reloading](../basics/testing.md).

## Checking the log

The game writes what it accepted and what it refused to [`Player.log`](../start/troubleshooting.md#find-the-playerlog). Lines about your mod start with `[Mod <your mod id>]`. When a skin does not show up, look there for the warnings described above: a skipped skin, an ignored file type or a texture over the size limit.

!!! note
    The released game [logs](../start/troubleshooting.md#find-the-playerlog) errors only. The detailed `[Mod ...]` lines appear only in development builds. So when the log shows nothing about your mod, check the skin selection in the game itself.
