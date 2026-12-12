# workcell-parts

Public fixtures, carriers, nests, and mounts from the Genetic Assemblies workcell.

Clone the Onshape document, edit your copy, and download the STL or STEP for a version that has already been printed or machined and tested. This repo stays light: a catalog, pictures, and the tested files. It is not a dump of every export.

Software that drives the workcell is not here.

## Parts

No tested parts are published yet. Each row will link a picture, a public Onshape document, and the tested files in this repo.

| Part | Made | Onshape | Picture | STL | STEP |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## How a part is linked

One folder per part. The table above points at the picture and the files. The part page is where the notes live, and that page links the STEP.

```text
parts/<slug>/
  README.md
  images/<slug>.jpg
  stl/<slug>.stl
  step/<slug>.step
```

A part page looks like this:

```markdown
# MFX plate carrier

Printed in PETG. Tested on a Hamilton STAR deck: five sites, NTR nests in front, plate pose matches the L5 teach.

![printed carrier on the deck](images/mfx-plt-car.jpg)

[Copy in Onshape](https://cad.onshape.com/documents/...)

Tested snapshot (2026-05-01):

- [STL](stl/mfx-plt-car.stl)
- [STEP](step/mfx-plt-car.step)
```

The root table then links those same paths, so a reader can open the STEP without leaving the catalog:

`[STEP](parts/mfx-plt-car/step/mfx-plt-car.step)`

## Clone an Onshape design

1. Open the Onshape link from the table or the part page.
2. Sign in and copy the document into your own account.
3. Edit the copy. This repo does not write back to Onshape.

The link has to be a **public** Onshape document, or people outside Genetic Assemblies cannot open or copy it. The STL and STEP in this repo are the tested snapshot, not a live sync of the Onshape workspace.

## What gets a folder

Add a part only after it has been printed or machined **and** tested on the workcell. Keep one tested snapshot, not the version history (`v3`, `v7`, scratch exports).

Say how it was made and what was checked: material or machine, date, and the fit that mattered (deck teach, plate pose, gripper clearance).

Do not add:

- Vendor CAD (Hamilton, Brooks, Inheco, and the rest). Link the manufacturer instead.
- Untested exports.
- Files over 100 MB. GitHub rejects them, and this repo is meant to stay small.

## License

Designs in this repository are released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) so they can be copied, modified, and manufactured.

Onshape documents remain in Onshape. Making one public, and linking it here, is what lets someone else clone and edit it.
