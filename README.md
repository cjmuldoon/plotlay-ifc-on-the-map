# An IFC model on the map, checked, priced and sent back

Smiley West, a terrace of ten houses in Karlsruhe modelled at the Karlsruhe Institute of Technology, taken through [Plotlay](https://www.getplotlay.com): placed on its real site from the file's own position, its storeys and properties read, plans and a section cut, its rooms made editable, checked against an IDS file, measured and priced, then exported as IFC and BCF. **Live version:** [getplotlay.com/showcase/ifc-on-the-map](https://www.getplotlay.com/showcase/ifc-on-the-map/)

![Smiley West in Plotlay's 3D view, on its site](visuals/3d-reference.jpg)

- **The file placed itself.** It gives its site's latitude and longitude (49.0332° N, 8.3910° E) and true north; Plotlay read both, and the ground floor plan cut from the model lies on the ten houses OpenStreetMap has at Indianaring 36 to 54.
- **5 of 12 IDS specifications pass.** Every failing element is named with the reason. IfcOpenShell's ifctester gives the same answer.
- **775 of 776 GlobalIds come back out unchanged** in the IFC export: every space, wall, door, window and floor slab that was made editable, and four of five storeys.
- **About €1.97 million, indicative**, for the fabric the model holds, with VAT (€1.77 million to €2.38 million).

[![Open in Plotlay](https://img.shields.io/badge/Open_in-Plotlay-1d4f91)](https://app.plotlay.io/?example=ifc-on-the-map)

## The model and its terms

`model/AC-20-Smiley-West-10-Bldg.ifc` is the "Smiley West" example (terraced houses, IFC 4, written by ARCHICAD 20) from the [KIT IFC Examples](https://www.ifcwiki.org/index.php?title=KIT_IFC_Examples), unzipped and otherwise unchanged: 985 elements on five storeys (281 walls, 170 doors, 80 windows, 140 spaces, 120 slabs, 120 railings, 30 stairs). The page says of its examples:

> These examples are made by the Institute for Applied Computer Science (IAI) at the Karlsruhe Institute of Technology (KIT), and are for unrestricted use. If you use these examples for publications, please provide the following source: Institute for Automation and Applied Informatics (IAI) / Karlsruhe Institute of Technology (KIT)

It is a teaching model of a real terrace, not the buildings' record drawings. Nothing here is a finding about the real houses.

## The IDS check

`ids/requirements.ids` holds 12 specifications written for this showcase: what a housing model should carry before it is checked, measured and priced. `reports/ids-report.csv` is Plotlay's report, a row per specification and element (275 of 822 elements fall short somewhere).

| Specification | Result | Checked | Fail | First reason |
|---|---|---:|---:|---|
| Walls say whether they are external | Fail | 281 | 19 | has no Pset_WallCommon.IsExternal |
| Walls say whether they are load bearing | Fail | 281 | 19 | has no Pset_WallCommon.LoadBearing |
| Walls have a material | Pass | 281 | 0 |  |
| Doors have a fire rating | Fail | 170 | 170 | has no Pset_DoorCommon.FireRating |
| Windows have a U-value | Fail | 80 | 80 | has no Pset_WindowCommon.ThermalTransmittance |
| Spaces have a long name | Pass | 140 | 0 |  |
| Spaces have a net floor area | Pass | 140 | 0 |  |
| Slabs say whether they are load bearing | Fail | 120 | 5 | has no Pset_SlabCommon.LoadBearing |
| Stairs are on a storey | Pass | 30 | 0 |  |
| No building element proxies | Pass | 0 | 0 |  |
| The building is classified | Fail | 1 | 1 | has no classification |
| External doors say they are external | Fail | 170 | 10 | has no Pset_DoorCommon.IsExternal |

![The IDS report in Plotlay](visuals/ids-report.jpg)

## Plans, a section and a sheet

`drawings/` holds what Plotlay cut from the model (the ground and first floor plans, a section through the second house) and a plan sheet of the ground floor that Plotlay drew from the rooms, walls and doors once they were made editable.

![The ground floor plan sheet](visuals/sheet-ground-floor.png)

## Quantities and an indicative price

810 of 985 elements from the model's quantity sets, 161 measured off their shapes, 14 counted only (`reports/quantities.csv`):

| What | Count | Length (m) | Area (m²) | Volume (m³) | From |
|---|---:|---:|---:|---:|---|
| Beam: I-SW-Eingang 100 x 150 | 10 | 36.485 |  | 0.12 | quantity sets |
| Column: Stahl 269029580 D100 | 20 | 49.6 |  | 0.396 | quantity sets |
| Door: IFC Doppeltür - Eine Öffnungsrichtung, external | 60 |  | 250.74 |  | quantity sets |
| Door: IFC Tür - Eine Öffnunsgrichtung | 20 |  | 37.17 |  | quantity sets |
| Door: Stocktür_1_Fl | 80 |  | 173.53 |  | quantity sets |
| Door: Stocktür_1_Fl, external | 10 |  | 29.51 |  | quantity sets |
| Railing: Geländer_Vert_gerade 11 | 120 | 130.488 |  |  | shapes |
| Slab: Aluminium 587913947 200 | 10 |  | 550.48 | 110.096 | quantity sets |
| Slab: Aluminium 587913947 98 | 10 |  | 63.93 | 6.253 | quantity sets |
| Slab: Stahlbeton 2784800804 120 | 60 |  | 121.53 | 14.584 | quantity sets |
| Slab: Stahlbeton 2784800804 180 | 30 |  | 1454.74 | 261.853 | quantity sets |
| Slab: Stahlbeton 2784800804 250 | 10 |  | 516.52 | 129.131 | quantity sets |
| Space: Lagern, Verteilen und Verkaufen | 10 |  | 45.82 | 112.423 | quantity sets |
| Space: Sonstige Nutzungen | 10 |  | 295.06 | 723.964 | quantity sets |
| Space: Wohnen und Aufenthalt | 120 |  | 1480.29 | 3868.496 | quantity sets |
| Stair | 30 |  |  | 71.41 | shapes |
| VirtualElement | 14 |  |  |  | counted |
| Wall: Holzrahmen_Wand 11, external | 11 | 9.077 | 21.79 | 0.735 | shapes |
| WallStandardCase: Beton-Wärmeschutz 250, external | 65 | 470.6 | 824.88 | 208.352 | quantity sets |
| WallStandardCase: Beton-Wärmeschutz 250 | 1 | 6.76 | 16.81 | 4.259 | quantity sets |
| WallStandardCase: Gips 275646950 100 | 70 | 187.176 | 395 | 39.544 | quantity sets |
| WallStandardCase: Kalksandstein 268899148 175 | 30 | 196.558 | 375.44 | 67.193 | quantity sets |
| WallStandardCase: Kalksandstein 268899148 200 | 28 | 192.43 | 451.27 | 91.287 | quantity sets |
| WallStandardCase: Kalksandstein 268899148 200, external | 36 | 243.36 | 616.1 | 124.332 | quantity sets |
| WallStandardCase: Stahlbeton 2816491304 200, external | 40 | 279.7 | 646.42 | 130.95 | quantity sets |
| Window: IFC Fenster - ein Panel, external | 80 |  | 95.92 |  | quantity sets |

Priced at typical rates (Plotlay indicative price book, Australia 2026, version 2026.10 (2026-10-18); Germany factors applied (labour 130%, materials 135%, products 115% of Australian prices); Prices exclude VAT; VAT at 19% is added at the end), before preliminaries, contingency, margin and tax:

| Section | Indicative |
|---|---:|
| Carpentry | €475,398 |
| Masonry | €471,357 |
| Concrete | €230,266 |
| Windows and glazing | €56,899 |
| Roofing | €35,604 |
| **Total with markups and VAT** | **€1,970,148** |

Indicative only. These figures come from typical published prices and estimates for the area, not from quotes: real costs depend on the site, access, the products chosen and the market at the time. Get written quotes from licensed trades before relying on any figure. There are no services, finishes, kitchens or bathrooms in the file, and every upper floor is priced at the price book's slab rate: this is the shell of ten houses, not what they cost to build.

## A design code over its rooms

With an indicative pack for Germany's Musterbauordnung, 20 upper floor windows have a sill at 770 mm, under the 800 mm below which a guard is expected; the other 40 pass. Reference only. Rules are simplified from published sources and may be out of date or incomplete. Verify with the current code and your council, certifier or relevant authority before relying on them.

## The round trip

`model/ifc-on-the-map.ifc` is Plotlay's IFC4 export of the project after the model was made editable, on a map grid (WGS 84 / UTM zone 32N). `bcf/` holds four saved views, one of them on a room whose window has a low sill, as BCF 2.1 and 3.0 topics with their cameras.

| From the model | Made editable | Same GlobalId out |
|---|---:|---:|
| Storeys | 5 | 4 |
| Spaces | 140 | 140 |
| Walls (standard case) | 270 | 270 |
| Walls (other) | 11 | 11 |
| Doors | 170 | 170 |
| Windows | 80 | 80 |
| Floor slabs | 100 | 100 |

Stairs, railings, columns, beams and the roof slabs are not made editable: they stay in the reference model and are not in the export. The roof storey holds no rooms, so it is not written as a storey. On the earth, all 140 spaces stand within a millimetre of where the model has them (`reports/checks.json`); a wall that is not a plain box can differ (279 mm at most in a sample of 60), because Plotlay takes a wall from its outline 1 m over the floor.

## Check it yourself

`python/check_ifc_on_the_map.ipynb` opens both IFC files with [IfcOpenShell](https://ifcopenshell.org), validates the export against the IFC4 schema and its rules, compares the GlobalIds, runs the IDS with ifctester and reads the BCF files.

```
pip install -r python/requirements.txt
jupyter lab python/check_ifc_on_the_map.ipynb
```

## What is here

| Folder | What |
|---|---|
| `model/` | The KIT file as it came, and Plotlay's IFC export |
| `ids/` | The IDS file |
| `bcf/` | The BCF 2.1 and 3.0 exports |
| `drawings/` | Plans and a section cut from the model, and a plan sheet |
| `reports/` | The IDS report, the quantities, the checks and the numbers quoted here |
| `python/` | The notebook and its requirements |
| `visuals/` | Pictures made in Plotlay |

## An earlier version

This repository first ran the same steps on buildingSMART's small "Simple-Scene" sample. That version is in the history.

## Licences

- The model: made by the Institute for Automation and Applied Informatics (IAI) at the Karlsruhe Institute of Technology (KIT), "for unrestricted use" (the full wording is above). Please give that source when you use it.
- Plotlay's IFC and BCF exports and the drawings are made from that model: keep its source with them. Our part, the IDS file, the reports and the pictures are CC BY 4.0 (`LICENSE-DATA`).
- The 3D pictures stand on Plotlay's dark map, drawn from OpenStreetMap data (ODbL, tiles Protomaps), over ground heights from LGL Baden-Württemberg (www.lgl-bw.de, dl-de/by-2-0) through [Mapterhorn](https://mapterhorn.com/attribution); the base map is OpenStreetMap's (ODbL).
- The notebook: MIT (`LICENSE`).

See `NOTICE` for the credits to keep.
