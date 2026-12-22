# Toilet paper holder for radiator bars

[Deutsch](README.md) | **English**

A 3D-printed toilet paper holder that fits onto two horizontal, round radiator bars without tools. The upper hook carries the weight, and the lower clip is meant to keep the holder from tipping away.

![Preview of the holder](ansicht/klopapierhalter-vorschau.png)

> **Status:** designed and calculated on a computer, not yet printed or tested on a radiator.

## Dimensions

| | |
|---|---|
| Bar diameter | 22.3 mm |
| Bar spacing, center to center | 44 mm |
| Roll | up to 120 mm in diameter and 104 mm wide |
| Cardboard core | more than 37 mm inside |
| Space behind the bars | about 10 mm recommended |

The file names give the dimensions: `d` is the diameter, `a` is the center-to-center spacing.

## Printing

1. First print `druck/probestueck_d22.3_a44.3mf`, the test piece (about 15 g), and try it on the cold radiator.
2. If the clip grips well, print `druck/halter_d22.3_a44.3mf`, the holder (about 109 g).

- **Material:** PETG. PLA can soften on a warm radiator.
- **Holder:** 5 walls, 25% infill. Check in your slicer that these settings were applied.
- **Orientation:** as in the file, lying on its side. According to the check, no supports are needed.

## Mounting

1. Let the radiator cool down.
2. Tilt the bottom of the part about 10 to 13° toward you and place the hook over the bar from above.
3. Press the bottom in until the clip snaps on.

## Load

Estimated values from a calculation. The goal was a safety factor of at least 2:

| Load | Safety factor | Deflection |
|---|---|---|
| 3 kg at the outer end | 2.76 | 4.2 mm |
| Pulling with 30 N (about 3 kg) | 2.24 | 5.0 mm |

With poor layer adhesion, the holder may break even below these loads. **Do not hold on to it or lean on it.** The clip's grip and long-term heat have not been tested. Have someone with experience check the design before you use it.

## Files

- `druck/`: print files (3MF)
- `ansicht/`: pictures and rotatable 3D views, labeled in German. Download the HTML files and open them in a browser. WebGL is not needed.
- `modell/`: editable source files in the Partdown text format (Claude, 3D Builds). Diameter and spacing are `bar_d` and `pitch` in `modell/halter/main.asm.txt`.

## Inspiration

Inspired by the [Radiator Towel Hook on Printables](https://www.printables.com/model/148277-radiator-towel-hook-different-sizes-for-all-common). This model was designed independently and contains no files from it.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), full text in [LICENSE](LICENSE). It covers all files in this repository: print files, model sources, 3D views, pictures and texts. You may use, change and share them, including commercially. Credit **alaschgari** as the creator, link to this repository and the license, and say whether you made changes.
