# workcell-parts

Hamilton STAR carriers are frequently sold second-hand for ~$1k each. This repo is a solution for labs that need custom carriers. 3D printing and CNC machining designs from this repo offer a significantly cheaper, faster, and more customizable solution.

Fixtures, carriers, nests, and mounts from the Genetic Assemblies workcell.

Clone the Onshape document, edit your copy, and download the STL or STEP from Onshape. This repo stays light: a catalog, pictures, pylabrobot definition, and notes. It is not a dump of every export.

## Design for a Hamilton STAR(let) liquid handler

<img src="images/hamilton-y-range.png" alt="Firmware Hamilton Y limits on the L5AC plate sites for 8, 10, 12, and 16 channels" width="920">

*Firmware Hamilton Y limits on the L5AC plate sites. [How these ranges are drawn](hamilton-starlet/).*

| Channels | Band | Span | Hamilton Y min | Hamilton Y max |
| --- | --- | --- | --- | --- |
| 8 | green | 63 mm | 69.0 mm | 543.5 mm |
| 10 | blue | 81 mm | 87.0 mm | 525.5 mm |
| 12 | yellow | 99 mm | 105.0 mm | 507.5 mm |
| 16 | red | 135 mm | 141.0 mm | 471.5 mm |

If random-access pipetting is required, ensure the center of the edgemost well is within these ranges. If plates are to be picked up by a random CO-RE gripper, ensure 6mm of space from the edge of the plate itself. >8ch robots require extra consideration on channel selection for pipetting and CO-RE mounted grippers.

## Deck Carrier Templates

Basic designs. Copy one into a final design and add the screw holes. Solid renders are Onshape shaded top previews with a transparent background, not screenshots. Sketch-only catalog images are top views of the public Onshape sketch on a white background. Dimensioned drawings are screenshots and live on the part page. Download 3d STEP from the Onshape copy.

The sketch origin is `(0, 0, 0)` in a PyLabRobot carrier definition. Deck assignment puts that origin at Hamilton Y = 63 mm. For Hamilton coordinates (`move_xyz`), Y = sketch X + 63 mm. For a PyLabRobot module location, measure X and Y from the sketch origin only.

| | Part | Note | Onshape |
| --- | --- | --- | --- |
| [<img src="parts/7-slot-carrier-extended/images/7-slot-carrier-extended.png" alt="7-slot carrier, extended" width="320">](parts/7-slot-carrier-extended/) | [7-slot carrier, extended](parts/7-slot-carrier-extended/) | Extends into the motion range of the autoload. Useful for the butt end of a thermal cycler. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/acc0d634aa16222a57145e5d) |
| [<img src="parts/7-slot-carrier/images/7-slot-carrier.png" alt="7-slot carrier" width="320">](parts/7-slot-carrier/) | [7-slot carrier](parts/7-slot-carrier/) | For wider items like thermal cyclers and heater shakers. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/7253de91f8ce887cf365cd51) |
| [<img src="parts/6-slot-carrier/images/6-slot-carrier.png" alt="6-slot carrier" width="320">](parts/6-slot-carrier/) | [6-slot carrier](parts/6-slot-carrier/) | Fits 5 SBS plate footprints. Fits MFX modules, modular tipracks, or Inheco CPAC. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/ff031b042e7f10d6d1019a64) |
| [<img src="parts/slot-slider-fixed/images/slot-slider-fixed.png" alt="slot slider, fixed" width="320">](parts/slot-slider-fixed/) | [Slot slider, fixed](parts/slot-slider-fixed/) | Fixes carriers to slot sliders on the deck. Engagement slot is z = 1.5 mm. Copy into new carrier designs. Designs that use this slider are not movable with the autoload. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/190f0878a2be08ca616f8049) |

## Deck Carriers

Production carriers. These have screw holes. All carriers fit within a 500 mm width and can be printed on a SOVOL SV08 Max 3D printer. A PyLabRobot library link will be added when the definition is published.

| | Part | Note | Onshape |
| --- | --- | --- | --- |
| [<img src="parts/odtc-2xhhs-16ch/images/odtc-2xhhs-16ch.png" alt="ODTC 2xHHS 16ch" width="320">](parts/odtc-2xhhs-16ch/) | [ODTC 2xHHS 16ch](parts/odtc-2xhhs-16ch/) | Designed for random-access reach for up to 16 channels across all 3 mounted devices. Can be mounted on rail 0, freeing space for 8 additional 6-slot carriers within the 54 mounting rails on STAR. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/0bf770a05b6110a838ca50c9) |
| [<img src="parts/mfx-plt-car/images/mfx-plt-car.png" alt="MFX plate carrier" width="320">](parts/mfx-plt-car/) | [MFX plate carrier](parts/mfx-plt-car/) | MFX plate carrier with the module screw holes. Use the [MFX fixture plate](parts/fixtureholes-mfx/) to fit true MFX modules. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/6c37c96640e131148708a9f0) |
| [<img src="parts/mfx-shaker-car/images/mfx-shaker-car.png" alt="MFX shaker carrier" width="320">](parts/mfx-shaker-car/) | [MFX shaker carrier](parts/mfx-shaker-car/) | Interchangeable fixture for 4x horizontal or 3x vertical Hamilton heater shakers on the same carrier. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/e7a3d9e519ee41990604d38f) |

## Carrier Module Footprints

Precisely measured screw hole locations for anything mounted to a carrier. The fixture plate is a shaded top preview. The other catalog images are top views of the public Onshape sketch, not the dimensioned sketches. Open a part page for the dimensioned sketch. The Onshape origin is the XY center for all individual-module definitions.

| | Part | Note | Onshape |
| --- | --- | --- | --- |
| [<img src="parts/fixtureholes-mfx/images/fixtureholes-mfx.png" alt="MFX fixture plate" width="320">](parts/fixtureholes-mfx/) | [MFX fixture plate](parts/fixtureholes-mfx/) | Adapts the holes from the MFX plate carrier to actual Hamilton MFX module screw hole dimensions. This riser is required because screws otherwise interfere with slot sliders on the Hamilton deck. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/548a71ceb5913f64f17f6300) |
| [<img src="parts/l5ac-plate-sites/images/l5ac-plate-sites.png" alt="L5AC plate sites" width="320">](parts/l5ac-plate-sites/) | [L5AC plate sites](parts/l5ac-plate-sites/) | Matches the precise deck locations of [PLT_CAR_L5AC](https://docs.pylabrobot.org/stable/resources/library/hamilton.html#plate-carriers). Sketch origin is `(0, 0, 0)` in the PyLabRobot carrier definition. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/b0b0aef60e297a2c2d7271b1) |
| [<img src="parts/odtc-module-footprint/images/odtc-module-footprint.png" alt="ODTC module footprint" width="320">](parts/odtc-module-footprint/) | [ODTC module footprint](parts/odtc-module-footprint/) | Inheco ODTC 96/384. Onshape origin is the module center. The plate-site point is at sketch X = 64 mm. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/e2086cb44df692cfa8839059) |
| [<img src="parts/inheco-cpac/images/inheco-cpac.png" alt="Inheco CPAC footprint" width="320">](parts/inheco-cpac/) | [Inheco CPAC](parts/inheco-cpac/) | Inheco CPAC module outline. Sketch only. Onshape origin is the module center. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/e3f3e810470d0fd41468e8cf) |
| [<img src="parts/hamilton-heater-shaker/images/hamilton-heater-shaker.png" alt="Hamilton Heater Shaker footprint" width="320">](parts/hamilton-heater-shaker/) | [Hamilton Heater Shaker](parts/hamilton-heater-shaker/) | Hamilton Heater Shaker 199034 module outline. Sketch only. Onshape origin is the module center. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/1dcd4981338bb23c6f4bcb12) |

## Maintenance parts

These are more complex than the deck carriers. Renders are isometric views, with sketches hidden. Download STEP from the Onshape copy. Although these are exact matches to Hamilton hardware, they can be manufactured and distributed by anyone as maintenance parts.

| | Part | Note | Onshape |
| --- | --- | --- | --- |
| [<img src="parts/iswap-mechanical-fuse/images/iswap-mechanical-fuse.png" alt="iSWAP mechanical fuse" width="320">](parts/iswap-mechanical-fuse/) | [iSWAP mechanical fuse](parts/iswap-mechanical-fuse/) | 3D printed with supports, or machined in aluminum. | [copy](https://cad.onshape.com/documents/f614e90736b0be483a538a88/w/cf561419d96fdba96eabfee7/e/54835fd28bb67db4873f3e8f) |
| [<img src="parts/iswap-bearing-slider/images/iswap-bearing-slider.png" alt="iSWAP bearing slider" width="320">](parts/iswap-bearing-slider/) | [iSWAP bearing slider](parts/iswap-bearing-slider/) | Must machine in brass to prevent galling of internal threads during repeated service adjustments. | [copy](https://cad.onshape.com/documents/f614e90736b0be483a538a88/w/cf561419d96fdba96eabfee7/e/44859527152fdfb507059583) |

## How a part is linked

One folder per part. The tables above show the render, the note, and the Onshape link. STL and STEP stay in Onshape.

```text
parts/<slug>/
  README.md
  images/<slug>.png
```

A part page looks like this:

```markdown
# MFX plate carrier

Printed in PLA. Tested on a Hamilton STAR deck: five sites, NTR nests in front, plate pose matches the L5 teach.

![printed carrier on the deck](images/mfx-plt-car.jpg)

[Copy in Onshape](https://cad.onshape.com/documents/...)
```

## Clone an Onshape design

1. Open the Onshape link from the table or the part page.
2. Sign in and copy the document into your own account.
3. Edit the copy, and download STEP from there. This repo does not write back to Onshape.

The link has to be a **public** Onshape document, or people outside Genetic Assemblies cannot open or copy it.

## What gets a folder

Add a folder for a part that is in the public Onshape document and meant to be used on the workcell. The folder holds the render and the note. Do not copy STL or STEP into the repo.

Say what it is for, and, once it has been printed or machined and tested, how it was made and what was checked: material or machine, date, and the fit that mattered (deck teach, plate pose, gripper clearance).

The new model must include a complete PyLabRobot definition

Do not add:

- Vendor CAD. Link the manufacturer instead.
- Files over 100 MB. GitHub rejects them, and this repo is meant to stay small.

## License

Original designs in this repository (deck carrier templates, production carriers, footprints, and the MFX fixture plate) are released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) so they can be copied, modified, and manufactured.

The iSWAP mechanical fuse and bearing slider are exact matches to Hamilton hardware. They are not released under CERN-OHL-P. They can be manufactured and distributed by anyone as maintenance parts.

Onshape documents remain in Onshape. Making one public, and linking it here, is what lets someone else clone and edit it.
