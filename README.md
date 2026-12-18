# workcell-parts

Public fixtures, carriers, nests, and mounts from the Genetic Assemblies workcell.

Clone the Onshape document, edit your copy, and download the STL or STEP from Onshape. This repo stays light: a catalog, pictures, and notes. It is not a dump of every export.

Software that drives the workcell is not here.

## Design for a liquid handler

A site that every channel must be able to pick has less travel as the head gets wider. Channels are 9 mm apart, so the head span is (channels − 1) × 9 mm: 63 mm on an 8-channel head, 99 mm on 12, 135 mm on 16.

The [range model](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/2c42b647f9e4d5b911b1a291) draws those limits on Onshape X, and stacks translucent green, yellow, and red. The overlap turns brown. The instrument is rotated 90° from that document, so the limits are Hamilton Y. Firmware Hamilton Y is Onshape X plus 60 mm, same sign. The document origin is firmware Y = 60 mm, not Y = 0. The numbers below are what you send.

The figure uses those same edges, shifted by 60 mm, as solid bands, so the colors stay separate. Green is 8 channels, yellow is 12, red is 16.

<img src="images/hamilton-y-range.png" alt="Firmware Hamilton Y limits for random access from any channel: 8-channel 66.0 to 540.5 mm, 12-channel 102.0 to 504.5 mm, 16-channel 138.0 to 468.5 mm" width="920">

| Channels | Band | Hamilton Y min | Hamilton Y max |
| --- | --- | --- | --- |
| 8 | green | 66.0 mm | 540.5 mm |
| 12 | yellow | 102.0 mm | 504.5 mm |
| 16 | red | 138.0 mm | 468.5 mm |

Each edge is a travel reference, firmware Y = 3.0 mm or Y = 603.5 mm, brought in by that head span. Put a well or pickup that every channel must reach inside the band for that head. The green ends are in range for 8 channels and out of range for 12 and 16.

This is a design limit, not a tested part, so it is not in the catalog below.

## Deck Carriers

Renders are top views of the public Onshape part studios. Sketches are hidden when a solid exists. Download STL and STEP from the Onshape copy.

The sketch origin is `(0, 0, 0)` in a PyLabRobot carrier definition. Assignment to the deck adds 60 mm in Y. For Hamilton coordinates (`move_xyz`), add 60 mm to a Y measured from the sketch origin. For a PyLabRobot module location, measure X and Y from the sketch origin only.

| | Part | Note | Onshape |
| --- | --- | --- | --- |
| [<img src="parts/7-slot-carrier-extended/images/7-slot-carrier-extended.png" alt="7-slot carrier, extended" width="220">](parts/7-slot-carrier-extended/) | [7-slot carrier, extended](parts/7-slot-carrier-extended/) | Extends into the motion range of the autoload. Useful for the butt end of a thermal cycler. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/acc0d634aa16222a57145e5d) |
| [<img src="parts/7-slot-carrier/images/7-slot-carrier.png" alt="7-slot carrier" width="220">](parts/7-slot-carrier/) | [7-slot carrier](parts/7-slot-carrier/) | For wider items like thermal cyclers and heater shakers. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/7253de91f8ce887cf365cd51) |
| [<img src="parts/6-slot-carrier/images/6-slot-carrier.png" alt="6-slot carrier" width="220">](parts/6-slot-carrier/) | [6-slot carrier](parts/6-slot-carrier/) | Fits 5 SBS plate footprints. Fits MFX modules, modular tipracks, or Inheco CPAC. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/ff031b042e7f10d6d1019a64) |
| [<img src="parts/slot-slider-fixed/images/slot-slider-fixed.png" alt="slot slider, fixed" width="220">](parts/slot-slider-fixed/) | [Slot slider, fixed](parts/slot-slider-fixed/) | Fixes carriers to slot sliders on the deck. Engagement slot is z = 1.5 mm. Copy into new carrier designs. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/190f0878a2be08ca616f8049) |

## Carrier Module Footprints

Precisely measured screw hole locations for anything mounted to a carrier. Renders are top views of the sketch. The Onshape origin is the XY center for all individual-module definitions.

| | Part | Note | Onshape |
| --- | --- | --- | --- |
| [<img src="parts/l5ac-plate-sites/images/l5ac-plate-sites.png" alt="L5AC plate sites" width="420">](parts/l5ac-plate-sites/) | [L5AC plate sites](parts/l5ac-plate-sites/) | Matches the precise deck locations of [PLT_CAR_L5AC](https://docs.pylabrobot.org/stable/resources/library/hamilton.html#plate-carriers). Sketch origin is `(0, 0, 0)` in the PyLabRobot carrier definition. | [copy](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/b0b0aef60e297a2c2d7271b1) |

## Maintenance parts

These are more complex than the deck carriers. Renders are isometric views, with sketches hidden. Download STL and STEP from the Onshape copy.

| | Part | Note | Onshape |
| --- | --- | --- | --- |
| [<img src="parts/iswap-mechanical-fuse/images/iswap-mechanical-fuse.png" alt="iSWAP mechanical fuse" width="220">](parts/iswap-mechanical-fuse/) | [iSWAP mechanical fuse](parts/iswap-mechanical-fuse/) | 3D printed with supports, or machined in aluminum. | [copy](https://cad.onshape.com/documents/f614e90736b0be483a538a88/w/cf561419d96fdba96eabfee7/e/54835fd28bb67db4873f3e8f) |
| [<img src="parts/iswap-bearing-slider/images/iswap-bearing-slider.png" alt="iSWAP bearing slider" width="220">](parts/iswap-bearing-slider/) | [iSWAP bearing slider](parts/iswap-bearing-slider/) | Must machine in brass to prevent galling of internal threads during repeated service adjustments. | [copy](https://cad.onshape.com/documents/f614e90736b0be483a538a88/w/cf561419d96fdba96eabfee7/e/44859527152fdfb507059583) |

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

Printed in PETG. Tested on a Hamilton STAR deck: five sites, NTR nests in front, plate pose matches the L5 teach.

![printed carrier on the deck](images/mfx-plt-car.jpg)

[Copy in Onshape](https://cad.onshape.com/documents/...)
```

## Clone an Onshape design

1. Open the Onshape link from the table or the part page.
2. Sign in and copy the document into your own account.
3. Edit the copy, and download STL or STEP from there. This repo does not write back to Onshape.

The link has to be a **public** Onshape document, or people outside Genetic Assemblies cannot open or copy it.

## What gets a folder

Add a folder for a part that is in the public Onshape document and meant to be used on the workcell. The folder holds the render and the note. Do not copy STL or STEP into the repo.

Say what it is for, and, once it has been printed or machined and tested, how it was made and what was checked: material or machine, date, and the fit that mattered (deck teach, plate pose, gripper clearance).

Do not add:

- Vendor CAD (Hamilton, Brooks, Inheco, and the rest). Link the manufacturer instead.
- Files over 100 MB. GitHub rejects them, and this repo is meant to stay small.

## License

Designs in this repository are released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) so they can be copied, modified, and manufactured.

Onshape documents remain in Onshape. Making one public, and linking it here, is what lets someone else clone and edit it.
