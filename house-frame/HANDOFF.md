# Realistic model builder kit: handoff

Last updated 2026-12-09. This doc covers everything decided and researched so far, the starter house design, the interactive 3D model, and what to do next.

- **3D model** (private to the owner until shared): https://claude.ai/artifact/9bYkVvRLKbFbUzKozNSLoP
- **Code**: `house-frame/index.html` in this repo (branch `claude/intelligent-noether-wjxcku`)

## Contents

1. [Summary](#1-summary)
2. [Product vision and requirements](#2-product-vision-and-requirements)
3. [Decision log](#3-decision-log)
4. [Background: how polygon models work](#4-background-how-polygon-models-work)
5. [Market research](#5-market-research)
6. [Starter design: gabled house](#6-starter-design-gabled-house)
7. [Panel attachment: hinge clips](#7-panel-attachment-hinge-clips)
8. [Trim](#8-trim)
9. [Hubs](#9-hubs)
10. [The 3D model](#10-the-3d-model)
11. [Open questions](#11-open-questions)
12. [Next steps](#12-next-steps)
13. [Sources](#13-sources)

## 1. Summary

A **rebuildable, realistic model-building kit** that uses the same idea as low-poly 3D models:

- A hidden internal **lattice** of **hubs** (nodes) joined by **sticks**, like a molecular model but with longer sticks.
- Every face of the lattice is made of triangles, so the frame is rigid without glue.
- **Panels** with realistic surfaces (shingles, brick, siding) snap onto the sticks and hide the frame completely.
- **Trim** pieces snap over the seams, as corner boards and ridge caps do on a real building.
- Everything comes apart and rebuilds into different shapes, like LEGO.

The **panels are the differentiator**. Stick-and-hub frames already exist as toys, and one kit (Geomag) has flat colour panels, but none produce a realistic, finished-looking model.

The first shape is a simple house with a gabled (two-sided, slanted) roof.

## 2. Product vision and requirements

### Rebuildable like LEGO

The kit must be **taken apart and rebuilt as different shapes**, not a one-off model. The house is the first shape, not the only one. This affects every part:

- **Standard stick lengths.** A small fixed set (ideally 2–4 lengths, chosen so they combine well) instead of lengths computed for one shape. The starter house uses 8 custom lengths, so it doesn't meet this yet.
- **Universal hubs.** Every hub must accept 3–8 sticks at any angle, so the same hub works in every position.
- **Standard panels.** Panels sized to the standard sticks (for example equilateral triangles, right triangles and squares), instead of custom pentagons and rectangles.
- **Shapes designed from the kit.** New designs (house, tower, barn, castle) should use only the standard parts. The 3D page should eventually check a design against the kit and flag parts that don't exist.

### Realistic, not a multicolour toy

Existing kits (Geomag, Flexistix, Joinks, Zometool) use bright multicolour parts and show off their frame. This product flips that:

- **The frame is hidden.** Sticks and hubs are structure only, fully covered in the finished model. Their colour doesn't matter to the look; the colour coding in the 3D page is only a build aid.
- **Panels carry the realism**: true-to-life colours and surfaces with molded relief or printing, such as shingles, roof tiles, brick, stone, siding, plaster and wood.
- **Details are separate snap-in parts**: windows, doors, chimneys and trim.
- **Seams must look clean** or read as natural joints. Trim solves this (section 8).

### The panels are the differentiator

"Has panels" alone isn't unique, because Geomag Classic Panels already has flat snap-in triangles and squares. The panel system needs a clear advantage. Candidate directions:

- **Panels that work at any angle**, because they clip onto sticks, not into fixed frames. They fit any shape flexible hubs make possible.
- **Surface panels** that make the model look finished, like a low-poly 3D object, not a see-through frame.
- **Panels that cover more than one triangle**, such as a whole wall or roof slope, with the braces hidden behind.
- **Interchangeable skins**: the same frame re-skinned as a different object (a house becomes a barn or a castle).

The first two together set it furthest apart from Geomag.

### Related markets

Architectural models, dollhouses, model railway buildings and tabletop game terrain. These customers already pay for realism and expect a standard scale, so choosing a scale early matters. It would also set the standard stick lengths.

## 3. Decision log

| Date | Decision | Status |
|---|---|---|
| 2026-12-09 | Lattice of hubs and sticks with snap-on panels; every face triangulated for rigidity | Decided |
| 2026-12-09 | First shape: gabled house, 20 × 30 cm footprint, 15 cm walls, 45° roof | Decided (starter only) |
| 2026-12-09 | Kit must be rebuildable into different shapes, like LEGO | Decided |
| 2026-12-09 | Panels are the product's differentiator | Decided |
| 2026-12-09 | Product is a realistic model builder, not a multicolour toy; frame hidden | Decided |
| 2026-12-09 | Panels cover whole flat faces; braces hidden behind them | Current plan |
| 2026-12-09 | Panels attach with alternating hinge-style clips on round sticks | Current plan |
| 2026-12-09 | Trim pieces snap over seams (corner boards, fascia, barge boards, ridge cap, base trim) | Current plan |
| 2026-12-09 | Hub: one universal 8-arm flexible star hub; magnetic steel ball as the alternative to test | Prototype both |
| Open | Standard stick lengths, scale, stick material and diameter | See section 11 |

## 4. Background: how polygon models work

These are the principles the kit borrows from 3D animation:

- **Everything is triangles.** Renderers draw only triangles. Artists often model with quads (four-sided faces), but each quad is split into two triangles. A triangle's three points always lie flat, so it can't bend or twist.
- **Triangles can be any size.** Detailed areas get many small triangles and flat areas a few large ones. Modelers keep sizes fairly even where a model bends, and avoid long thin "sliver" triangles.
- **Neighbouring triangles meet at any angle** (the dihedral angle). About 180° looks flat, small tilts add up to a curve, and a sharp angle makes a crisp edge.
- **Smooth versus hard edges.** Each corner stores a surface direction (normal). Blending normals makes flat triangles look smooth; artists mark which edges stay sharp.

Applied to the kit:

- **Triangles make the frame rigid.** A triangle can't change shape unless a stick changes length, so a fully triangulated frame holds its shape even with floppy hubs. A square face without a diagonal brace will sag.
- **Coplanar triangles can share one panel**, just as 3D software can show a flat quad made of two triangles.
- **Euler's formula** checks a closed design: nodes − sticks + triangles = 2.

## 5. Market research

### Existing stick-and-hub kits

| Kit | Sticks | Hubs | Panels | Notes |
|---|---|---|---|---|
| **Geomag Classic Panels** | One length: 58 mm magnetic rods | Steel balls (about 12.7 mm, third-party measurement) | Yes: flat colour triangles and squares that clip into rod frames | Closest competitor. Any angle at the ball. 35-piece set: 12 rods, 12 balls, 11 panels. Recycled-plastic and glitter versions exist. |
| **Zometool** | Several lengths in golden-ratio steps; smallest about 46 mm centre to centre | Rigid ball with fixed holes | Not offered, as far as found | Very precise but only certain angles. Not suited to any-angle panels. |
| **Fat Brain Toys Joinks** | Wooden dowels: 7.5, 12.5, 20 cm (3, 5, 8 in) | Silicone, 1–5 prongs | None | Flexible hubs; ages 3+. 76-piece set: 10 short, 15 medium, 12 long sticks. |
| **Hape Flexistix** | Bamboo sticks, larger scale | Silicone | None | Kits build domes, truss bridges and towers. |
| **Connect-a-Straw** | Drinking straws | Flexible connectors | None | Classroom engineering kit. |

All of these are multicolour and show their frame. None aims at realistic, finished models.

### Flexible connectors: what they are

A flexible connector is a soft hub (silicone, rubber or TPU, a bendable 3D-printing plastic) with sockets or prongs that grip the sticks. Because each socket bends, one hub fits any angle.

Types found:

1. **Molded multi-prong hubs**: one piece with 2–6 arms (Joinks, Flexistix).
2. **Tube hubs**: short pieces of plastic or silicone tubing. Cheapest DIY option; used for classroom polyhedra.
3. **3D-printed TPU hubs**: any arm count and stick size. Some designs print a bendy TPU base with a stiff PLA top.
4. **Strap or loop hubs**: flexible loops tie stick ends together (older patents).

Lessons from people who built them:

- **Friction is the hardest part.** A tight fit holds well but is hard to assemble; one dome builder's PVC hubs failed in heat, and silicone, natural rubber and neoprene all behaved differently.
- **TPU is the usual print material.** One builder printed a full TPU dome kit (10 days, almost three 1 kg rolls). An MIT student switched to TPU for better fit and easier assembly.
- **Square and pentagon faces sag** with flexible hubs; triangulated faces stay rigid.

DIY and printable references:

- Star Hub Kit (Living Architecture Systems Group): flexible 3D-printed polyhedra hubs, non-commercial Creative Commons licence.
- Printables "Geodesic dome connector – Bogdan style": TPU base, PLA top.
- MIT Fab class icosahedron kit with TPU connectors.
- Geodesic Help Group threads on a full TPU kit and on better hub design.
- University of Iowa notes on tubing hubs for stick polyhedra.
- Patent US6478649: flexible connector for struts of different sizes.

Links are in section 13.

## 6. Starter design: gabled house

Dimensions (all editable in the 3D page):

- Footprint **20 × 30 cm**
- Walls **15 cm** high
- Ridge at **25 cm** (roof rise 10 cm), giving a **45° roof pitch**

### Nodes (10)

| Node | Type | Position (x, y, z) in cm | Sticks |
|---|---|---|---|
| F1, F2, F3, F4 | Floor corners | (0,0,0) (20,0,0) (20,30,0) (0,30,0) | 5, 4, 5, 4 |
| E1, E2, E3, E4 | Eave corners (wall tops) | Same as F1–F4 at z = 15 | 5, 6, 5, 6 |
| R1, R2 | Ridge ends | (10,0,25) (10,30,25) | 4, 4 |

x is the width, y is the length, z is up. The front gable is at y = 0.

### Sticks (24)

| Key | Length | Qty | Used for |
|---|---|---|---|
| A | 14.1 cm | 4 | Rafters (eave to ridge) |
| B | 15.0 cm | 4 | Wall corners (vertical) |
| C | 20.0 cm | 4 | Floor short edges, gable wall tops |
| D | 25.0 cm | 2 | Gable diagonals |
| E | 30.0 cm | 5 | Floor long edges, eaves, ridge |
| F | 33.2 cm | 2 | Roof diagonals |
| G | 33.5 cm | 2 | Long wall diagonals |
| H | 36.1 cm | 1 | Floor diagonal |

Lengths run from node centre to node centre. When cutting, add the depth each stick sits inside its hub.

Diagonal braces were placed to balance the sticks per node: F1–F3 (floor), F2–E1 and F4–E3 (gables), F1–E4 and F3–E2 (long walls), E4–R1 and E2–R2 (roof).

Check: 10 nodes − 24 sticks + 16 triangles = 2. The shape is convex and fully triangulated, so the frame is rigid.

The "Rafters = walls" preset (rise ≈ 11.18 cm) makes the rafters 15 cm, the same as the wall corners, cutting the house to 7 lengths.

### Panels (7)

Panels cover whole flat faces, not single triangles. The diagonal braces sit hidden behind them.

| Panel | Qty | Shape | Size | Clips each |
|---|---|---|---|---|
| Floor | 1 | Rectangle | 20 × 30 cm | 10 |
| Long wall | 2 | Rectangle | 30 × 15 cm | 10 |
| Gable end | 2 | Pentagon | 20 cm wide, 15 cm at the sides, 25 cm at the peak | 8 |
| Roof slope | 2 | Rectangle | 30 × 14.1 cm | 8 |

### Angles

- Wall to wall: 90°
- Wall to roof at the eaves: 135° inside (90° + pitch)
- Roof to roof at the ridge: 90° inside (180° − 2 × pitch)
- Gable to roof along the sloped edges: 90°

Other design notes:

- **Roof overhang**: make the roof panels larger than the frame instead of extending the lattice.
- **Doors and windows**: cutouts in the wall panels, filled with snap-in detail parts. They don't affect the lattice.

## 7. Panel attachment: hinge clips

- In a closed shape, every outside edge stick lies between two faces, so two panels meet on it. In the house, **15 sticks carry two panels** (wall corners, eaves, rafters, ridge, floor edges) and **9 carry none**: the 7 diagonal braces and the 2 gable wall tops sit hidden behind a panel.
- **Sticks are round.** Each panel edge has C-shaped clips that snap around the stick.
- The two panels sharing a stick have **alternating clips**, like the knuckles of a door hinge, so they never collide. The clips turn around the round stick, so the panels can meet at **any angle**, which a rebuildable kit needs.
- The 3D page uses one clip pair per ~8 cm of stick, starting just past the hub: 62 clips in the starter house.
- Options considered and set aside: clipping panels to the hidden braces (only works for multi-triangle panels), clipping at hubs only (crowds the hubs), overlapping panels (needs two edge types).

## 8. Trim

Where two panels meet on a stick there's a visible seam whose width changes with the angle. Real buildings cover the same joints with trim, so the kit does too. An angle-shaped trim piece snaps over each two-panel stick after the panels are on, hiding the stick, the clips and the seam. Trim is also a natural set of realistic detail parts to sell.

| Trim piece | Where | Qty | Length | Bend (inside angle) |
|---|---|---|---|---|
| Corner board | Wall corners | 4 | 15 cm | 90° |
| Fascia | Wall to roof, along the eaves | 2 | 30 cm | 135° |
| Barge board | Gable to roof, along the sloped edges | 4 | 14.1 cm | 90° |
| Ridge cap | Roof peak | 1 | 30 cm | 90° |
| Base trim | Floor to wall | 4 | 20 and 30 cm | 90° |

Open question: bend angles change with each shape, so a rebuildable kit needs bendable or hinged trim, or a few standard angles.

## 9. Hubs

### Requirements

1. Any angle, 3–8 sticks, so one hub works everywhere.
2. Hidden and compact, fitting inside the corner where panels meet.
3. Stick ends left clear so the hinge clips can reach close to the hub.
4. Easy to take apart and rebuild without wearing out.

Because the hub is hidden, unused arms don't matter. That allows **one universal hub with spare arms that fold inward**, instead of separate 3-, 4-, 5- and 6-arm parts.

### Options

| Option | How it works | Pros | Cons |
|---|---|---|---|
| **A. Flexible star hub, 8 arms** (main candidate) | Silicone or TPU hub with 8 short sleeve arms; sticks push in, spare arms fold away | One part for every node; any angle; cheap to mold or print in TPU | Bulkier at the corner; arms can pull loose if too soft |
| **B. Magnetic steel ball** (Geomag-style) | Steel ball; magnet in each stick end | Smallest hub; any angle and number; fastest to rebuild | Magnets cost more and hold less; child-safety care needed |
| **C. Snap ball-and-socket** | Stick-end sockets snap onto a ball | Firm click | Sockets crowd above about 6 sticks; precise manufacturing |
| **D. Tube hub** | Silicone tubing joined at the middle | Prototype immediately, very cheaply | Not a product: messy and inconsistent |

Option set aside: 3D-printed custom nodes with holes at exact angles. They're accurate but shape-specific, so they don't fit a rebuildable kit.

In the starter house, 10 identical star hubs are needed: 48 arms hold sticks and 32 fold away. The busiest nodes (E2, E4) use 6 arms. The hub's size sets how much of each stick is left for clips.

### Prototype plan

1. Test proportions with silicone tubing and dowels (option D).
2. Prototype the star hub (A) and the magnetic ball (B) side by side.
3. Test grip strength, fit inside tight corners, clip clearance, and how a 6-stick node feels to build.

## 10. The 3D model

`house-frame/index.html` is a single self-contained page using three.js 0.160.0 from jsDelivr. Open it in a browser or use the published artifact link at the top.

### Using it

- Drag to rotate, scroll or pinch to zoom, right-drag to pan.
- Click a **stick** for its length, ends, slope, which panels attach to it and how many clips, and its trim piece.
- Click a **node** for every stick it connects, each stick's angle up or down from level, and how many hub arms are used and folded away.
- Click a length in the **key** to highlight every stick of that length.
- **Dimensions**: change width, length, wall height and roof rise, or pick a preset (Starter, Rafters = walls, Steep roof, Tall cottage). All tables and angles update. Units: cm or inches.
- **View**:
  - Frame, See-through or Solid panels.
  - "Lift panels off" pulls panels, clips and trim away from the frame.
  - Hub type: flexible star hub, magnetic steel ball or plain node.
  - Toggles for node names, stick lengths, hinge clips and trim.
- Tables below the model: cut list, nodes (with hub summary), panels (with clips each), and hinge clips and trim.
- Settings are remembered in the viewer's browser (localStorage key `houseframe.v1`).

### Code layout

- `DEF`: the 24 sticks as `[nodeA, nodeB, role]`. The diagonal choices live here.
- `PANELS`: the 7 panels as `[name, kind, ordered node list]` (cyclic, so convex fan triangulation works).
- `TRIM`: stick role to trim piece name and colour.
- `HUBS`: hub types (body size, colour, material, arm count).
- `model()`: node positions from the dimensions, stick lengths, and length groups (rounded to 0.1 cm).
- `build()`: the three.js scene: sticks, hubs (sleeve arms, folded spare arms or magnet caps), panels, alternating hinge clips (children of their panel, so they lift off with it) and trim (two boards per seam, one on each panel's plane). Model coordinates (x, y, z-up) map to three.js as `(x − w/2, z, −(y − l/2))`.
- `applyView()`: panel mode, transparency, lift-off distance, clip and trim visibility.
- `tables()`: cut list, node, panel and trim tables, angle readout and hub summary.

### Testing

Checked in headless Chromium at desktop and phone widths: no script errors, no sideways scroll at 390 px, and all view modes render. The test browser had no internet, so three.js was served from a local copy of the same version.

## 11. Open questions

1. **Standard stick lengths and scale.** Which 2–4 lengths? Should they follow a model-railway or dollhouse scale?
2. **Stick material and diameter**: wood dowel, carbon rod or plastic. Sets clip and hub sleeve sizes.
3. **Hub choice**: flexible star hub or magnetic ball, after prototyping.
4. **Trim angles**: bendable trim, hinged trim, or a set of standard angles.
5. **Panel system for a rebuildable kit**: standard triangles and squares versus larger multi-triangle panels, and how surface texture continues across neighbouring panels.
6. **Panel thickness at seams**: how much gap the clips leave, and whether trim always covers it.

## 12. Next steps

1. Prototype the frame with silicone tubing and dowels to check proportions and the hinge-clip idea.
2. Write a printable, adjustable TPU star hub design (arm count, stick diameter, arm length, wall thickness).
3. Choose the standard stick lengths and scale, then redesign the house using only those lengths.
4. Add a kit check to the 3D page that flags any stick or panel not in the kit.
5. Give the 3D model realistic panel surfaces (shingle roof, siding walls, door and windows) to show the finished look.
6. Write a script that takes any triangulated design and outputs a parts list, panel templates with clip positions, and printable hub files.

## 13. Sources

Kits:

- [Geomag Classic Panels 35 pcs (Very)](https://www.very.co.uk/geomag-geomag-classic-panelsnbsp35-pcs/1601324161.prd)
- [Geomag Classic 60 pcs (Littlewoods)](https://www.littlewoods.com/geomag-classicnbsp60-pcs/1601277362.prd)
- [Geomag Supercolor Panels Recycled (Geomag)](https://www.geomagworld.com/en/product/geomag-supercolor-panels-recycled-52-pcs/)
- [Magnetic stick set comparison (GeoMeTRiCPLaY)](https://hjreggel.net/gmtrcply/magsticks/index.html)
- [Geomag (STEM Learning)](https://stem.org.uk/node/225162)
- [Zometool parts chart](https://zometool.com/parts-chart)
- [Zometool strut measurements (Mindat)](https://www.mindat.org/a/exploring_crystal_lattices_introduction)
- [Zometool (Wikipedia)](https://en.wikipedia.org/wiki/Zometool)
- [Joinks (Albee Baby)](https://albeebaby.com/products/fat-brain-toys-joinks)
- [Joinks (The Therapy Store)](https://www.thetherapystore.com.au/joinks)
- [Joinks (Lowe's)](https://lowes.com/pd/Fat-Brain-Toys-Fat-Brain-Toys-174-Joinks-8482-Stick-and-Connector-Building-System-76/1002984124)
- [Hape Flexistix geodesic kit (Mumzworld)](https://www.mumzworld.com/en/hape-flexistix-geodesic-structure-bamboo-building-kit-177pcs-410904)
- [Flexistix Construct and Explore (Exploratorium)](https://exploratoriumstore.com/collections/maker-kits-1/products/flexistix-construct-and-explore)
- [Flexistix Leonardo's Elements (Purdue)](https://engineering.purdue.edu/INSPIRE/flexistix-leonardos-elements)
- [Connect-a-Straw (Purdue)](https://engineering.purdue.edu/INSPIRE/connect-a-straw-structures-construction-kit)

Flexible connectors:

- [Low-Tech Polyhedron Models (University of Iowa)](https://homepage.divms.uiowa.edu/~goodman/algebrabook.dir/polymodels.html)
- [Slow, flexible & cheap (dotat.at)](https://dotat.at/:/7FFQZ)
- [Star Hub Kit (PDF)](https://www.philipbeesleystudioinc.com/wp-content/uploads/2022/12/Star-Hub-Kit-230203.pdf)
- [Geodesic dome connector, Bogdan style (Printables)](https://www.printables.com/model/175330-geodesic-dome-connector-bogdan-style)
- [3D printing icosahedron kit (MIT Fab class)](https://fab.cba.mit.edu/classes/863.25/people/YufengZhao/projects/week-4-3d-printing-icosahedron-kit)
- [Geodesic Help: 3D printed connector kit](https://groups.google.com/g/GeodesicHelp/c/ITxUijdRQ_w)
- [Geodesic Help: Design of a better hub](https://groups.google.com/g/GeodesicHelp/c/WVNShxVRr0c)
- [US6478649 flexible connector patent](https://patents.google.com/patent/US6478649)
