# Design for a Hamilton STAR(let) liquid handler

The graphic and table are for reference. They may not be updated as often as the [Onshape range model](https://cad.onshape.com/documents/81023851edd9cbabee8bae06/w/bd4a7f115933b768987c02f1/e/2c42b647f9e4d5b911b1a291), which is the ground truth.

Channels are 9 mm apart, so the head span is (channels − 1) × 9 mm. The range model draws each span in from the STAR channel limits, firmware Y = 6.0 mm and Y = 606.5 mm. The instrument is rotated 90° from Onshape for easy editing on a wider screen, so Onshape X is Hamilton Y. Firmware Hamilton Y is Onshape X plus 63 mm, same sign. The document origin is firmware Y = 63 mm, not Y = 0.

<img src="../images/hamilton-y-range.png" alt="Firmware Hamilton Y limits on the L5AC plate sites for 8, 10, 12, and 16 channels" width="920">

| Channels | Band | Span | Hamilton Y min | Hamilton Y max |
| --- | --- | --- | --- | --- |
| 8 | green | 63 mm | 69.0 mm | 543.5 mm |
| 10 | blue | 81 mm | 87.0 mm | 525.5 mm |
| 12 | yellow | 99 mm | 105.0 mm | 507.5 mm |
| 16 | red | 135 mm | 141.0 mm | 471.5 mm |

If random-access pipetting is required, ensure the center of the edgemost well is within these ranges. If plates are to be picked up by a random CO-RE gripper, ensure 6mm of space from the edge of the plate itself. >8ch robots require extra consideration on channel selection for pipetting and CO-RE mounted grippers.
