# Toilet paper holder for radiator bars

[Deutsch](README.md) | **English**

A 3D-printed toilet paper holder that fits onto two horizontal, round radiator bars without tools. The upper hook carries the weight, and the lower clip is meant to keep the holder from tipping away.

![Preview of the holder](ansicht/klopapierhalter-vorschau.png)

> **Status:** designed and calculated on a computer, not yet printed or tested on a radiator.

## Sizes

First measure the bar diameter and the spacing from bar center to bar center. That is the same as from top edge to top edge.

| Diameter | Spacing | Holder | Test piece | Safety factor, leaning | Safety factor, pulling |
|---|---|---|---|---|---|
| 20 mm | 40 mm | [Holder](druck/halter_d20_a40.3mf), 106 g | [Test piece](druck/probestueck_d20_a40.3mf), 14 g | 2.87 | 2.25 |
| 20 mm | 44 mm | [Holder](druck/halter_d20_a44.3mf), 107 g | [Test piece](druck/probestueck_d20_a44.3mf), 14 g | 2.85 | 2.31 |
| 20 mm | 50 mm | [Holder](druck/halter_d20_a50.3mf), 110 g | [Test piece](druck/probestueck_d20_a50.3mf), 15 g | 2.94 | 2.22 |
| 22 mm | 40 mm | [Holder](druck/halter_d22_a40.3mf), 107 g | [Test piece](druck/probestueck_d22_a40.3mf), 14 g | 2.80 | 2.22 |
| 22 mm | 44 mm | [Holder](druck/halter_d22_a44.3mf), 109 g | [Test piece](druck/probestueck_d22_a44.3mf), 15 g | 2.79 | 2.24 |
| 22 mm | 50 mm | [Holder](druck/halter_d22_a50.3mf), 111 g | [Test piece](druck/probestueck_d22_a50.3mf), 16 g | 2.76 | 2.24 |
| 22.3 mm | 40 mm | [Holder](druck/halter_d22.3_a40.3mf), 107 g | [Test piece](druck/probestueck_d22.3_a40.3mf), 14 g | 2.78 | 2.21 |
| 22.3 mm | 44 mm | [Holder](druck/halter_d22.3_a44.3mf), 109 g | [Test piece](druck/probestueck_d22.3_a44.3mf), 15 g | 2.76 | 2.24 |
| 22.3 mm | 50 mm | [Holder](druck/halter_d22.3_a50.3mf), 111 g | [Test piece](druck/probestueck_d22.3_a50.3mf), 16 g | 2.71 | 2.22 |
| 25 mm | 44 mm | [Holder](druck/halter_d25_a44.3mf), 110 g | [Test piece](druck/probestueck_d25_a44.3mf), 16 g | 2.75 | 2.17 |
| 25 mm | 50 mm | [Holder](druck/halter_d25_a50.3mf), 112 g | [Test piece](druck/probestueck_d25_a50.3mf), 17 g | 2.68 | 2.23 |

- **Clip:** all sizes use the same clearance, which has not been tested yet. So always print the test piece first.
- **25 mm with 40 mm spacing** is missing: the gap is too narrow, and the check found no way to hook the holder on.
- **Roll:** up to 120 mm in diameter and 104 mm wide, cardboard core more than 37 mm inside
- **Space behind the bars:** about 10 mm recommended
- **File names:** `d` is the diameter, `a` is the center-to-center spacing.

## Printing

1. First print the test piece in your size and try it on the cold radiator.
2. If the clip grips well, print the holder in the same size.

- **Material:** PETG. PLA can soften on a warm radiator.
- **Holder:** 5 walls, 25% infill. Check in your slicer that these settings were applied.
- **Orientation:** as in the file, lying on its side. According to the check, no supports are needed.

## Mounting

1. Let the radiator cool down.
2. Tilt the bottom of the part about 10 to 13° toward you and place the hook over the bar from above.
3. Press the bottom in until the clip snaps on.

## Load

Estimated values from a calculation. The goal was a safety factor of at least 2 with no more than 6 mm of deflection:

| Load | Safety factor | Deflection |
|---|---|---|
| Leaning: 3 kg at the outer end | 2.68 to 2.94 | 4.0 to 4.4 mm |
| Pulling with 30 N (about 3 kg) | 2.17 to 2.31 | 4.9 to 5.0 mm |

With poor layer adhesion, the holder may break even below these loads. **Do not hold on to it or lean on it.** The clip's grip and long-term heat have not been tested. Have someone with experience check the design before you use it.

## Files

- `druck/`: print files (3MF)
- `ansicht/`: pictures and rotatable 3D views of the 22.3 mm / 44 mm size, labeled in German. Download the HTML files and open them in a browser. WebGL is not needed.
- `modell/`: editable source files in the Partdown text format (Claude, 3D Builds). Diameter and spacing are `bar_d` and `pitch` in `modell/halter/main.asm.txt`, set to 22.3 and 44 mm.

## Inspiration

Inspired by the [Radiator Towel Hook on Printables](https://www.printables.com/model/148277-radiator-towel-hook-different-sizes-for-all-common). This model was designed independently and contains no files from it.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), full text in [LICENSE](LICENSE). It covers all files in this repository: print files, model sources, 3D views, pictures and texts. You may use, change and share them, including commercially. Credit **alaschgari** as the creator, link to this repository and the license, and say whether you made changes.
