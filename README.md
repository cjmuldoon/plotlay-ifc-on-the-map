# An IFC model on the map, checked, priced and sent back

buildingSMART's openly licensed sample house, an IFC4 file, taken through [Plotlay](https://www.getplotlay.com): placed on the map from its own position, a plan cut, its rooms made editable, checked against an IDS file, measured and priced, then exported as IFC and BCF. **Live version:** [getplotlay.com/showcase/ifc-on-the-map](https://www.getplotlay.com/showcase/ifc-on-the-map/)

![The sample house in Plotlay's 3D view](visuals/3d-ref_16x9.png)

- **The file placed itself.** It carries an IfcMapConversion to WGS 84 / UTM zone 60S (EPSG:32760); Plotlay read it and stood the model at 8.4622° S, 179.0801° E.
- **5 of 9 IDS specifications pass.** Every failing element is named with the reason. IfcOpenShell's ifctester gives the same answer.
- **All 8 elements made editable come back out with their GlobalIds unchanged** in the IFC export (the storey, the spaces, the walls and the floor slab), so another program updates the elements instead of making new ones.
- **About A$27,000, indicative**, for the walls, floor and roof the model holds (A$25,500 to A$29,300).

[![Open in Plotlay](https://img.shields.io/badge/Open_in-Plotlay-1d4f91)](https://app.plotlay.io/?example=ifc-on-the-map)

## The model

`model/Building-Architecture.ifc` is the architecture model of the "Simple-Scene" sample in [buildingSMART/Sample-Test-Files](https://github.com/buildingSMART/Sample-Test-Files) (`IFC 4.0.2.1 (IFC 4 ADD2 TC1)/Simple-Scene`), unchanged: 16 elements on one storey (4 Wall, 3 Slab, 3 BuildingElementProxy, 2 Space, 1 Furniture, 1 Chimney, 1 Roof, 1 SpatialZone), in millimetres, written by BIM_Tools - Sketchup_IFC_manager - 5.6.0. It is a small scene made to teach IFC, not a real building.

## The IDS check

`ids/requirements.ids` holds 9 specifications written for this showcase: what a small house model should carry before it is checked and priced. `reports/ids-report.csv` is Plotlay's report, a row per specification and element.

| Specification | Result | Checked | Fail |
|---|---|---:|---:|
| Walls have a material | Pass | 4 | 0 |
| Walls have a net side area | Pass | 4 | 0 |
| Walls say whether they are external | Fail | 4 | 4 |
| Slabs have a fire rating | Fail | 3 | 2 |
| Spaces have a long name | Pass | 2 | 0 |
| Spaces have a net floor area | Fail | 2 | 2 |
| No building element proxies | Fail | 3 | 3 |
| The model has a named roof | Pass | 1 | 0 |
| The building is classified | Pass | 1 | 0 |

![The IDS report in Plotlay](visuals/ids-report.png)

## Quantities and an indicative price

From the model's quantity sets where it has them, else measured off its shapes (`reports/quantities.csv`):

| What | Count | Length (m) | Area (m²) | Volume (m³) | From |
|---|---:|---:|---:|---:|---|
| BuildingElementProxy: geo-reference | 1 |  |  | 0.006 | shapes |
| BuildingElementProxy: origin | 1 |  |  | 1 | shapes |
| BuildingElementProxy: sand bedding | 1 |  |  | 6.346 | shapes |
| Chimney: house - chimney | 1 |  |  |  | counted |
| Furniture: house - kitchen | 1 |  |  | 0.801 | shapes |
| Roof: house - roof | 1 |  |  |  | counted |
| Slab: house - groundfloor | 1 |  | 25.75 | 6.438 | quantity sets |
| Slab: house - roof - slab left | 1 |  | 22.4 | 6.72 | quantity sets |
| Slab: house - roof - slab right | 1 |  | 31.21 | 9.364 | quantity sets |
| Space: house - entry hall | 1 |  | 6.08 | 4.459 | shapes |
| Space: house - living room | 1 |  | 18.5 | 13.563 | shapes |
| SpatialZone: house - gross volume | 1 |  |  | 143.556 | shapes |
| Wall: house - outer wall - house left | 1 | 6 | 21.15 | 4.231 | quantity sets |
| Wall: house - outer wall - house right back | 1 | 4.2 | 8.93 | 1.786 | quantity sets |
| Wall: house - outer wall - house right front | 1 | 1.8 | 6.35 | 1.269 | quantity sets |
| Wall: plumbing wall | 1 | 3.8 | 6.86 | 0.165 | quantity sets |

Priced at typical rates (Plotlay indicative price book, Australia 2026, version 2026.10 (2026-10-18); Australia (national) factors applied (labour 100%, materials 100%, products 100% of Australian prices); Prices exclude GST; GST at 10% is added at the end):

| Line | Quantity | Indicative |
|---|---:|---:|
| New framed wall, lined both sides and set: Wall, plumbing wall | 6.86 m2 | A$924 |
| Roof framing | 22.4 m2 | A$1,327 |
| Roof framing | 31.21 m2 | A$1,849 |
| Concrete slab on ground | 25.75 m2 | A$3,427 |
| New masonry wall: Wall, house - outer wall - house left | 21.15 m2 | A$4,154 |
| New masonry wall: Wall, house - outer wall - house right back | 8.93 m2 | A$1,754 |
| New masonry wall: Wall, house - outer wall - house right front | 6.35 m2 | A$1,247 |
| Metal roof sheeting with sarking and flashings: Slab, house - roof - slab left | 22.4 m2 | A$1,718 |
| Metal roof sheeting with sarking and flashings: Slab, house - roof - slab right | 31.21 m2 | A$2,394 |
| **Total, with margins and tax as the estimate's settings have them** | | **A$26,961** |

Indicative only. These figures come from typical published prices and estimates for the area, not from quotes: real costs depend on the site, access, the products chosen and the market at the time. Get written quotes from licensed trades before relying on any figure.

## A design code over its rooms

With an indicative pack of Australian housing notes, the living room's ceiling in this model is 2,200 mm against ≥ 2,400 mm for a habitable room; the entry hall passes as a passageway. The model was not designed to that code: the point is that the check reads the height from the IFC space and names the element. Reference only. Rules are simplified from published sources and may be out of date or incomplete. Verify with the current code and your council, certifier or relevant authority before relying on them.

## The round trip

`model/ifc-on-the-map.ifc` is Plotlay's IFC4 export of the project after the model's rooms and walls were made editable, on the same grid (WGS 84 / UTM zone 60S). `bcf/` holds the saved views as BCF 2.1 and 3.0 topics with their cameras and the room's GlobalId. The two roof slabs, the roof, the chimney, the kitchen bench and the proxies were not made editable: they stay in the reference model and are not in the export.

| Made editable | In | Same GlobalId out |
|---|---:|---:|
| Storey | 1 | 1 |
| Spaces | 2 | 2 |
| Walls | 4 | 4 |
| Floor slab | 1 | 1 |

## Check it yourself

`python/check_ifc_on_the_map.ipynb` opens both IFC files with [IfcOpenShell](https://ifcopenshell.org), validates the export against the IFC4 schema and its rules, compares the GlobalIds, reads the map conversion, runs the IDS with ifctester and reads the BCF files.

```
pip install -r python/requirements.txt
jupyter lab python/check_ifc_on_the_map.ipynb
```

## Read it carefully

- **A sample scene, not a building.** The numbers show what the tools do with it, nothing about housing.
- **The price is indicative**: typical published rates for the fabric the model holds, not a quote. A model with no doors, windows, services or finishes prices none.
- **The design code result is for reference only.**
- **The IDS file is ours**, written for this showcase. A real one comes from a client's information requirements.
- **Where the model lands is only as good as its IfcMapConversion.**
- **Positions.** On the map grid, the two spaces and the three outer walls come back out within 3 mm of where the model has them (`reports/checks.json`). The thin plumbing wall, which is not a plain box, comes out about a metre shorter at one end: Plotlay takes a wall from its outline 1 m over the floor. Walls are exported from the storey's floor to the room height.
- **Plotlay's export adds a roof and gable ends of its own** where a building has rooms; the model's own roof element stays in the reference model, so it is not one of the ids compared.

## What is here

| Folder | What |
|---|---|
| `model/` | The buildingSMART file as it came, and Plotlay's IFC export |
| `ids/` | The IDS file |
| `bcf/` | The BCF 2.1 and 3.0 exports |
| `reports/` | The IDS report, the quantities and the numbers quoted here |
| `python/` | The notebook and its requirements |
| `visuals/` | Pictures made in Plotlay |

## Licences

- The model: © buildingSMART International Ltd., [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), unchanged. Plotlay's IFC and BCF exports are adapted from it and carry the same licence and credit.
- The IDS file, the reports and the pictures: CC BY 4.0 (`LICENSE-DATA`), crediting buildingSMART International for the model.
- The notebook: MIT (`LICENSE`).

See `NOTICE` for the credits to keep.
