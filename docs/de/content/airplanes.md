# Flugzeug-Skins

Eine Lackierung (Skin) ist ein neuer Anstrich für ein Flugzeug, das es im Spiel schon gibt. Das Modell bleibt genau gleich; deine Mod bringt nur neue Bilder mit, die darauf gemalt werden. Du malst also auf das vorhandene UV-Layout des Flugzeugs (die flache Abwicklung, die festlegt, welcher Teil des Bildes wo auf dem Modell landet), dasselbe, das auch die eingebauten Lackierungen nutzen. Ein ganz neuer Flugzeugtyp mit eigenem Modell ist keine Lackierung: siehe [Neue Flugzeuge](new-airplanes.md).

Eine Mod-Lackierung verhält sich wie eine eingebaute:

- Sie erscheint in jeder Lackierungsauswahl neben den eingebauten: im Panel des Flugzeugs, in den Standard- und Zufallseinstellungen der Flotte und im Bestellfenster.
- Sie ist von Anfang an freigeschaltet.
- Sie kommt mit der Aufgabe **Paint Airplane** aufs Flugzeug, wie jede andere Lackierung.
- Sie gehört zu dem Pool, aus dem die Zufallseinstellung wählt.

!!! tip "Beispieldateien"
    Beispieldateien für Flugzeug-Skins findest du im [Beispielordner auf Google Drive](https://drive.google.com/open?id=15fkBMoUdIB0wkL8wjuqEwflo2xZqbXni&usp=drive_fs). Nimm sie als Vorlage dafür, wie deine eigenen Dateien aussehen sollen.

## Schnellstart { #quick-start }

1. Lege einen Mod-Ordner mit einem Ordner `Airplanes/` darin an:

    ```text
    Mods/
      my_mod/
        Airplanes/
          config.json
          DesertRat_BaseMap_1001.png
    ```

2. Schreib das hier in `Airplanes/config.json`:

    ```json
    {
      "Skins": {
        "DesertRat": {
          "Airplane": "spitfire"
        }
      }
    }
    ```

3. Male `DesertRat_BaseMap_1001.png` auf das UV-Layout der Spitfire und speichere es als PNG.
4. Öffne **Hauptmenü → Mods** und drücke **Refresh**, damit das Spiel den neuen Mod-Ordner findet. Prüfe, dass **my_mod** eingeschaltet ist, und lade einen Spielstand.

Die Lackierung **DesertRat** steht jetzt in der Lackierungsauswahl der Spitfire.

## Der Ordner `Airplanes/` { #the-airplanes-folder }

Alles für deine Lackierungen liegt im Ordner `Airplanes/` der Mod:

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

- PNGs dürfen in Unterordnern von `Airplanes/` liegen, du kannst sie also sortieren, wie du willst. Das Spiel erkennt eine Datei allein an ihrem Namen.
- Groß- und Kleinschreibung spielt bei Dateinamen keine Rolle: `desertrat_basemap_1001.png` wird ebenfalls gefunden.
- Gelesen wird nur die `config.json`, die direkt in `Airplanes/` liegt. Eine `config.json` in einem Unterordner nicht.
- Jeder andere Dateityp wird ignoriert, mit einer Warnung im [Log](../start/troubleshooting.md#find-the-playerlog).

## `config.json` { #configjson }

`config.json` listet deine Lackierungen unter `Skins`. Jede Lackierung bekommt einen Eintrag, benannt nach ihrer **Skin-Id**. Die Skin-Id gibt auch den Texturen und dem Vorschaubild der Lackierung ihren Namen.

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

| Schlüssel | Pflicht | Was er bewirkt |
|---|---|---|
| `Skins` | ja | Ein Eintrag pro Lackierung. Der Schlüssel jedes Eintrags ist die Skin-Id (hier `DesertRat`). |
| `Airplane` | ja | Das Flugzeug, auf das die Lackierung gemalt wird. Eine Id aus [Flugzeug-Ids](#airplane-ids). |
| `Name` | nein | Der Name, den die Lackierungsauswahl zeigt. Ein Text für alle Sprachen. Ohne ihn wird die Skin-Id angezeigt. |
| `BaseSkin` | nein | Die eingebaute Lackierung, von der deine ausgeht. Ihr Material wird kopiert, und jede Textur, die deine Mod nicht mitbringt, bleibt die dieser Lackierung. Ohne ihn wird die erste Lackierung des Flugzeugs genommen (siehe [Flugzeug-Ids](#airplane-ids)). |
| `HiddenMarkings` | nein | Die Markierungen, die das Spiel auf deiner Lackierung nicht zeichnen soll, weil deine Textur sie schon malt. Siehe [Markierungen des Spiels ausblenden](#hiding-the-games-markings). Ohne ihn werden alle Markierungen gezeigt. |
| `MarkingImages` | nein | Eigene Bilder für die Kokarden, die Nose-Art und den Seitenleitwerk-Streifen. Siehe [Eigene Markierungsbilder](#your-own-marking-images). |
| `MarkingTextColor`, `PlaneLetterColor` | nein | Die Farbe von Staffelcode und Buchstabe und die des Buchstabens allein, z. B. `"#101010"`. Siehe [Textfarbe](#text-colour). Ohne sie die Farbe des Flugzeugs, auf das die Lackierung gemalt wird. |
| `Designation` | nein | Die Kennung, die jedes Flugzeug in dieser Lackierung bekommt, ausgedacht (`"#-"` für eine Zahl vor dem Kreuz) oder fest (`"1-"`). Siehe [Die Kennung der Lackierung](#the-skins-designation). Ohne ihn behält das Flugzeug die Kennung seines Typs. |
| `SquadronCode`, `PlaneLetter`, `SerialNumber` | nein | Feste Texte, die statt Staffelcode, Flugzeugbuchstabe und Seriennummer des Spiels gezeigt werden. Siehe [Eigener Staffelcode, Buchstabe und eigene Seriennummer](#your-own-squadron-code-letter-and-serial-number). |

!!! warning
    Die Datei muss gültiges JSON bleiben: keine Kommentare, keine Kommas am Ende.

### Markierungen des Spiels ausblenden { #hiding-the-games-markings }

Das Spiel zeichnet auf jedes Flugzeug Markierungen: den Staffelcode und den Buchstaben des Flugzeugs neben der Kokarde, die Seriennummer, die Kokarden und den Seitenleitwerk-Streifen. Code, Buchstabe und Seriennummer denkt sich das Spiel für jedes Flugzeug aus. Malt deine Textur zum Beispiel schon einen eigenen Staffelcode, wären beide zu sehen. Trag die Markierungen, die deine Textur malt, in `HiddenMarkings` ein, dann lässt das Spiel sie auf beiden Seiten des Flugzeugs weg:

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

| Markierung | Was sie ist |
|---|---|
| `LeftText` | Der Staffelcode, der Teil der Kennung vor dem `-` (`U5` von `U5-G`). |
| `Fuselage` | Die Kokarde am Rumpf. |
| `RightText` | Der eigene Buchstabe des Flugzeugs, der Teil der Kennung nach dem `-` (`G` von `U5-G`). |
| `Nose` | Die Nose-Art, die manche eingebauten Lackierungen tragen. |
| `Wing` | Die Kokarde oben auf dem Flügel. |
| `UnderWing` | Die Kokarde unter dem Flügel. |
| `FinFlash` | Der Streifen am Seitenleitwerk. |
| `SerialNumber` | Die Seriennummer des Flugzeugs, z. B. `PT255`. |

Jeder Name blendet die Markierung auf beiden Seiten des Flugzeugs aus, Backbord und Steuerbord zusammen; eine Seite allein lässt sich nicht ausblenden. Groß- und Kleinschreibung spielen keine Rolle. Ein Name, der nicht in dieser Liste steht, wird übersprungen, mit einer Warnung im [Log](../start/troubleshooting.md#find-the-playerlog). Ein [neues Flugzeug](new-airplanes.md) nimmt denselben Schlüssel in seinem Eintrag unter `Airplanes` an, für die Lackierungen in seinem eigenen Ordner; dort nimmt es auch `MarkingImages`, `SquadronCode`, `PlaneLetter` und `SerialNumber` an.

### Eigene Markierungsbilder { #your-own-marking-images }

Das Spiel zeichnet die Kokarden, die Nose-Art und den Seitenleitwerk-Streifen als Decals auf das Flugzeug, nicht als Teil deiner Textur. Eine Lackierung kann das Bild jeder dieser Markierungen mit `MarkingImages` gegen ein eigenes Bild tauschen. Jeder Eintrag nennt eine Markierung und die Bilddatei dafür:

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

| Markierung | Was sie ersetzt |
|---|---|
| `Fuselage` | Die Kokarde am Rumpf. |
| `Nose` | Die Nose-Art, auf beiden Seiten. |
| `Wing` | Die Kokarde oben auf dem Flügel. |
| `UnderWing` | Die Kokarde unter dem Flügel. |
| `FinFlash` | Der Streifen am Seitenleitwerk. Der linke Bildrand zeigt zur Nase. |

- Das Bild liegt wie deine Texturen im Ordner `Airplanes/`, wenn du magst in einem Unterordner. Das Spiel findet es allein am Dateinamen, Groß- und Kleinschreibung spielen keine Rolle, und eine Datei darf für mehrere Markierungen dienen. Bei einem [neuen Flugzeug](new-airplanes.md) liegt es im eigenen Ordner des Flugzeugs.
- Nimm ein PNG mit transparentem Hintergrund: Auf dem Flugzeug erscheint nur die Form. Ein JPEG hat keine Transparenz und erscheint als ausgefülltes Rechteck. Der Rand einer Form wird dort geschnitten, wo das Bild halb durchsichtig ist; ein sehr schwacher Schimmer verschwindet also, und ein weicher Rand wird scharf.
- Das Bild wird ganz gezeichnet, in der Größe und an der Stelle, die das Flugzeug für diese Markierung vorgibt. Zeichne es also in der Form der eingebauten: rund für die Kokarden, quadratisch für die Nose-Art. Es gelten dieselben Grenzen wie für Texturen (4096 × 4096 Pixel, 10 MB).
- Eine Markierung, die du weglässt, behält das Bild des Spiels. Malt deine Textur sie stattdessen, blende sie mit `HiddenMarkings` aus.
- `Nose` erscheint nur auf einem Flugzeug, dessen Markierungen einen Nasenpunkt haben, und das ist heute die Kittyhawk. Bei den anderen Flugzeugen wird ein `Nose`-Bild angenommen, aber nichts gezeichnet.
- Nur diese fünf Markierungen nehmen ein Bild an. Staffelcode, Buchstabe und Seriennummer sind Text: siehe nächster Abschnitt.
- Ein Name, der keine der fünf ist, oder eine Datei, die der Ordner nicht enthält, wird mit einer Warnung im [Log](../start/troubleshooting.md#find-the-playerlog) übersprungen, und das Bild des Spiels bleibt.

### Eigener Staffelcode, Buchstabe und eigene Seriennummer { #your-own-squadron-code-letter-and-serial-number }

Das Spiel denkt sich für jedes Flugzeug einen Staffelcode, einen Buchstaben und eine Seriennummer aus. Eine Lackierung kann stattdessen eigene Texte zeigen:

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

| Schlüssel | Was er ersetzt |
|---|---|
| `SquadronCode` | Der Staffelcode, der Teil der Kennung vor dem `-` (`XR` von `XR-Q`). |
| `PlaneLetter` | Der eigene Buchstabe des Flugzeugs, der Teil nach dem `-` (`Q` von `XR-Q`). |
| `SerialNumber` | Die Seriennummer, z. B. `P7350`. |

Jeder Schlüssel, der in der Datei steht, ersetzt den Text des Spiels auf beiden Seiten, für jedes Flugzeug in dieser Lackierung. Ein Schlüssel, den du weglässt, behält den Text des Spiels, und `""` zeigt nichts. Ein Text von dir erscheint auch auf einem Flugzeug, das keinen eigenen Code oder Buchstaben hat, aber nicht, wenn `HiddenMarkings` diese Markierung ausblendet. Es ändert sich nur, was auf dem Flugzeug gezeichnet wird: Kennung und Seriennummer, die das Spiel dem Flugzeug gibt, bleiben in den Menüs und im Spielstand, wie sie sind. Um die Kennung selbst zu ändern und das Spiel für jedes Flugzeug eine Zahl oder Buchstaben ausdenken zu lassen, nimm [`Designation`](#the-skins-designation). Nimm Großbuchstaben und Ziffern: Die Schrift des Spiels hat keine anderen, und ein fehlendes Zeichen wird weggelassen.

### Textfarbe { #text-colour }

Staffelcode und Buchstabe nehmen die Textfarbe des Flugzeugs, auf das deine Lackierung gemalt wird oder an das dein neues Flugzeug angelehnt ist: Sky bei einer Spitfire. Auf einem hellen Flugzeug ist das schwer zu lesen. Gib deine eigene Farbe als Hex-Farbe an, so wie Bildprogramme sie schreiben (`#` und sechs Ziffern für Rot, Grün und Blau):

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

| Schlüssel | Was er färbt |
|---|---|
| `MarkingTextColor` | Staffelcode und Buchstabe. |
| `PlaneLetterColor` | Nur den Buchstaben, z. B. in der Staffelfarbe wie bei deutschen Kennungen. Ohne ihn nimmt der Buchstabe `MarkingTextColor`. |

Ein Schlüssel, den du weglässt, behält die Farbe des Spiels. Ein Wert, der keine Farbe ist, wird übersprungen, mit einer Warnung im [Log](#checking-the-log). Die Seriennummer behält ihre eigene Farbe. Ein [neues Flugzeug](new-airplanes.md) nimmt beide Schlüssel auch in seinem Eintrag unter `Airplanes` an, für die Lackierungen in seinem eigenen Ordner. Eine Lackierung, die du unter `Skins` für ein neues Flugzeug hinzufügst, übernimmt dessen Farben nicht: Gib ihr eigene `MarkingTextColor` und `PlaneLetterColor`.

### Die Kennung der Lackierung { #the-skins-designation }

Manche Lackierungen malen ihre eigene Kennung, zum Beispiel die Zahl eines deutschen Jägers vor dem Kreuz. `Designation` gibt jedem Flugzeug in dieser Lackierung eine passende Kennung, in den Menüs, im Crew-Fenster und im Spielstand ebenso wie auf dem Rumpf:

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

Es funktioniert wie `Designation` bei einem [neuen Flugzeug](new-airplanes.md#designation): `#` wird zu einer Zahl, `?` zu einem Buchstaben, und jedes andere Zeichen bleibt, wie du es geschrieben hast. `"#-"` ergibt `1-`, `2-`, `3-` ...; `"G1-?K"` ergibt `G1-AK`, `G1-BK` ...; eine Kennung ohne `#` oder `?`, wie `"1-"`, wird genau so verwendet, für jedes Flugzeug in der Lackierung.

- Das Flugzeug bekommt die Kennung, wenn es in der Lackierung bemalt wird oder schon mit ihr ankommt. Seine Kennung ändert sich nur, wenn die alte nicht zur Lackierung passt: Wird ein `"#-"`-Flugzeug in einer anderen `"#-"`-Lackierung bemalt, behält es seine Zahl.
- Bemalst du es in einer Lackierung ohne `Designation`, bekommt es wieder die Kennung seines Flugzeugtyps.
- Flugzeuge im Spielstand behalten ihre Kennung; änderst du `Designation` später, betrifft das nur Flugzeuge, die danach bemalt werden.
- Malt deine Textur Code und Zahl selbst, trag `"HiddenMarkings": ["LeftText", "RightText"]` ein, damit das Spiel nicht seine eigenen darüber zeichnet. Ohne das zeichnet das Spiel die Kennung als Abziehbilder.

### Wann eine Lackierung übersprungen wird { #when-a-skin-is-skipped }

Eine Lackierung wird weggelassen, mit einer Warnung im [Log](../start/troubleshooting.md#find-the-playerlog), wenn:

- sie kein `Airplane` nennt,
- das genannte `Airplane` nicht existiert,
- im Ordner keine `<skinId>_BaseMap_1001.png` liegt.

## Texturen { #textures }

Die Texturnamen folgen der Benennung der Spielgrafik, mit deiner Skin-Id davor. Größere Flugzeuge verteilen ihren Anstrich auf mehrere Bilder, sogenannte Kacheln (Tiles), nummeriert 1001, 1002 und 1003.

| Datei | Was sie bemalt |
|---|---|
| `<skinId>_BaseMap_1001.png` | Grundfarbe von Kachel 1001 (UVs mit U von 0 bis 1). **Pflicht.** |
| `<skinId>_BaseMap_1002.png`, `<skinId>_BaseMap_1003.png` | Grundfarbe von Kachel 1002 (U von 1 bis 2) und Kachel 1003 (U ab 2). |
| `<skinId>_Specular_1001.png`, `<skinId>_Specular_1002.png`, `<skinId>_Specular_1003.png` | Glanzfarbe (Specular) jeder Kachel. |

- Pflicht ist nur die Grundfarbe von Kachel 1001.
- Eine Kachel, die du weglässt, behält die Textur der Basis-Lackierung. So kannst du auch nur einen Teil eines Flugzeugs neu bemalen.
- Eine Kachel, für die das Material der Basis-Lackierung keinen Platz hat, wird ignoriert.
- Eine Textur darf höchstens 4096 × 4096 Pixel und 10 MB groß sein, dieselben Grenzen wie bei Objekt-Grafik (siehe [Objekte und Modelle](objects.md)). Eine Datei über der Grenze wird nicht verkleinert, sondern mit einer Warnung im [Log](../start/troubleshooting.md#find-the-playerlog) übersprungen.

### Vorschaubild { #thumbnail }

`<skinId>.thumbnail.png` ist das Symbol, das die Lackierungsauswahl für deine Lackierung zeigt, höchstens 512 × 512 Pixel und 10 MB. Es ist optional: Ohne eines wird das Symbol der Basis-Lackierung gezeigt.

## Flugzeug-Ids { #airplane-ids }

Diese Ids trägst du bei `Airplane` ein. Die zweite Spalte ist die erste Lackierung des Flugzeugs, die genommen wird, wenn du `BaseSkin` weglässt.

| `Airplane` | Erste (Standard-)Lackierung |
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

## Spielstände und ausgeschaltete Mods { #saves-and-disabled-mods }

Das Spiel speichert eine Mod-Lackierung unter der Id `mod_<modId>_<skinId>`, in Kleinbuchstaben. Dein `DesertRat` in der Mod `my_mod` wird also als `mod_my_mod_desertrat` gespeichert. Weil die Mod-Id darin steckt, kommen sich zwei Mods nie in die Quere, und deine Skin-Id braucht kein eigenes Präfix.

- Nennt ein Spielstand eine Lackierung, deren Mod nicht mehr eingeschaltet ist, bekommt das Flugzeug wieder seine erste Lackierung, und die Lackierung verschwindet aus den Standard- und Zufallseinstellungen der Flotte.
- Szenen, die ein Flugzeug außerhalb deines Stützpunkts zeigen, also das Abfangen beim Scramble und Absturzstellen, zeigen das eingebaute Aussehen des Flugzeugs. Das gilt genauso für die eingebauten Lackierungen.

## Änderungen sehen { #seeing-your-changes }

Lackierungen werden bei jedem Laden eines Levels gelesen. Ein Neustart ist nicht nötig.

| Du hast geändert... | So siehst du es |
|---|---|
| Ein Lackierungs-PNG oder `Airplanes/config.json` in einer Mod, die das Spiel schon kennt | Lade ein Level (einen Spielstand laden reicht). |
| Einen neuen Mod-Ordner oder einen `Airplanes/`-Ordner, der beim Spielstart leer war | Drücke im Mods-Fenster auf **Refresh** und lade dann ein Level. |

Mehr zum Testablauf unter [Testen und neu laden](../basics/testing.md).

## Das Log prüfen { #checking-the-log }

Das Spiel schreibt in [`Player.log`](../start/troubleshooting.md#find-the-playerlog), was es angenommen und was es abgelehnt hat. Zeilen zu deiner Mod beginnen mit `[Mod <deine Mod-Id>]`. Taucht eine Lackierung nicht auf, such dort nach den oben beschriebenen Warnungen: eine übersprungene Lackierung, ein ignorierter Dateityp oder eine Textur über der Größengrenze.

!!! note
    Das veröffentlichte Spiel schreibt nur Fehler ins Log. Die ausführlichen `[Mod ...]`-Zeilen erscheinen nur in Entwickler-Builds. Steht im [Log](../start/troubleshooting.md#find-the-playerlog) also nichts zu deiner Mod, prüfe die Lackierungsauswahl direkt im Spiel.
