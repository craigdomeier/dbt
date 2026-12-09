# House frame toy: handoff

## Goal

A static physical toy built on the same idea as polygon 3D models:

- An internal **lattice** of **nodes** (hubs) joined by **sticks**, like a molecular model but with longer sticks.
- **Panels** snap onto the lattice to form the visible surfaces.
- Every face of the lattice is split into triangles, so the frame is rigid without glue.

The first build is a simple house with a gabled (two-sided, slanted) roof.

### Requirement: rebuildable like LEGO

The owner wants the toy to be **taken apart and rebuilt as different shapes**, like LEGO, not a one-off model. The house is the first shape, not the only one. This affects every part:

- **Standard stick lengths.** A small fixed set (ideally 2–4 lengths, chosen so they combine well) instead of lengths computed for one shape. The current house uses 8 custom lengths, so it doesn't meet this yet.
- **Universal hubs.** Nodes must accept sticks at many angles and in varying numbers (about 3–8), so the same hub works in any position. This favours flexible connectors over shape-specific 3D-printed nodes.
- **Standard panels.** Panels sized to the standard sticks (for example equilateral triangles, right triangles and squares) that clip onto any stick of the matching length, instead of custom pentagons and rectangles.
- **Shapes designed from the kit.** New designs (house, tower, dome, animals) should be built from the standard parts. The 3D page should eventually check a design against the kit and flag sticks or panels that don't exist in it.

### Differentiator: the panels

The owner confirmed (2026-12-09) that the **snap-on panels are what sets this toy apart**. The frame (sticks plus flexible hubs) is a known idea: Hape Flexistix and Fat Brain Toys Joinks already sell it, with no panels.

Caveat from market research: **Geomag Classic Panels** (58 mm magnetic rods, steel balls, flat triangle and square panels) already has snap-in panels. "Has panels" alone is not unique, so the panel system needs a clear advantage over Geomag's. Candidate directions to decide on:

- **Panels that work at any angle**, because they clip onto sticks, not hubs, and so fit frames that flexible hubs make possible.
- **Surface panels**: printed or textured (roof tiles, windows, doors, brick, fur, scales) so models look finished, like a low-poly 3D model, not a see-through frame.
- **Panels that cover more than one triangle**, such as a whole wall or roof slope, with the braces hidden behind.
- **Interchangeable skins**: the same frame re-skinned as a different object.

### Vision: a realistic model builder

The owner confirmed (2026-12-09) that the toy is meant to be a **realistic model builder**, not a bright multicolour construction toy. Existing kits (Geomag, Flexistix, Joinks, Zometool) all use multicolour parts and show their frame. For this product:

- **The frame is hidden.** Sticks and hubs are structure only, covered by panels in the finished model. Their colour doesn't matter to the look (the colour coding in the 3D page is only a build aid).
- **Panels carry the realism**: true-to-life colours and surfaces with molded relief or printing, such as roof shingles or tiles, brick, stone, siding, plaster and wood.
- **Details are separate snap-in parts**, such as windows, doors, chimneys and trim.
- **Seams between panels** need to look clean or read as natural joints (roof ridges, wall corners).
- **Related markets to look at**: architectural models, dollhouses, model railway buildings and tabletop game terrain. These customers already value realism and scale, so a standard scale may matter.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | Interactive 3D model and build sheet. A single self-contained page that loads three.js 0.160.0 from jsDelivr. Open it in a browser, or view the published artifact. |
| `HANDOFF.md` | This document. |

Published artifact (private to the owner until shared): https://claude.ai/artifact/9bYkVvRLKbFbUzKozNSLoP

## Starter design

Dimensions (all editable in the page):

- Footprint **20 × 30 cm**
- Walls **15 cm** high
- Ridge at **25 cm** (roof rise 10 cm), giving a **45° roof pitch**

### Nodes (10)

| Node | Type | Position (x, y, z) in cm |
|---|---|---|
| F1–F4 | Floor corners | (0,0,0) (20,0,0) (20,30,0) (0,30,0) |
| E1–E4 | Eave corners (wall tops) | Same as F1–F4 at z = 15 |
| R1, R2 | Ridge ends | (10,0,25) (10,30,25) |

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

Lengths run from node centre to node centre. When cutting, add the depth each stick sits inside its node.

The diagonal braces were placed to balance the number of sticks at each node: F1–F3 (floor), F2–E1 and F4–E3 (gables), F1–E4 and F3–E2 (long walls), E4–R1 and E2–R2 (roof).

Sticks per node: F1 5, F2 4, F3 5, F4 4, E1 5, E2 6, E3 5, E4 6, R1 4, R2 4.

Check: 10 nodes − 24 sticks + 16 triangles = 2 (Euler's formula for a closed shape). The shape is convex and fully triangulated, so the frame is rigid.

### Panels (7)

Panels cover whole flat faces, not single triangles. The diagonal braces sit hidden behind them.

| Panel | Qty | Shape | Size |
|---|---|---|---|
| Floor | 1 | Rectangle | 20 × 30 cm |
| Long wall | 2 | Rectangle | 30 × 15 cm |
| Gable end | 2 | Pentagon | 20 cm wide, 15 cm at the sides, 25 cm at the peak |
| Roof slope | 2 | Rectangle | 30 × 14.1 cm |

### Panel attachment: hinge clips (current plan)

- **15 sticks carry two panels** (wall corners, eaves, rafters, ridge, floor edges). **9 carry none**: the 7 diagonal braces and the 2 gable wall tops sit hidden behind a panel.
- Sticks are round. Each panel edge has C-shaped clips that snap around the stick. The two panels sharing a stick have **alternating clips**, like the knuckles of a door hinge, so they never collide and can meet at **any angle**, which a rebuildable kit needs.
- In the 3D page there's one clip pair per ~8 cm of stick, kept clear of the hubs: 62 clips in the starter house. Floor and long walls get 10 clips each, gables and roof slopes 8 each.
- Other options considered: clipping panels to the hidden braces (only works for multi-triangle panels), clipping at hubs only (crowds the hubs), overlapping panels (needs two edge types).

### Trim (hides the seams)

An angle-shaped trim piece snaps over each two-panel stick after the panels are on, hiding the stick and the seam. This matches real buildings and is a natural set of realistic detail parts.

| Trim piece | Where | Qty | Bend (inside angle) |
|---|---|---|---|
| Corner board | Wall corners | 4 | 90° |
| Fascia | Wall to roof, along the eaves | 2 | 135° |
| Barge board | Gable to roof, along the sloped edges | 4 | 90° |
| Ridge cap | Roof peak | 1 | 90° |
| Base trim | Floor to wall | 4 | 90° |

Open question: trim bend angles change with the shape, so a rebuildable kit needs either flexible or hinged trim, or a set of standard angles.

### Hubs (current prototype plan)

Requirements: any angle, 3–8 sticks, hidden and compact inside the panel corners, stick ends left clear for the hinge clips, and rebuildable without wearing out.

Because the hub is hidden, one **universal 8-arm flexible star hub** can serve every node: sticks push into soft sleeve arms, and unused arms fold inward behind the panels. The starter house uses 10 identical hubs: 48 arms hold sticks and 32 fold away. The busiest nodes (E2, E4) use 6 arms.

The 3D page has a **Hub** selector to compare:

- **Flexible star hub (8 arms)**: the main candidate. Silicone or TPU.
- **Magnetic steel ball**: the strongest alternative (Geomag-style). It's the smallest hub, but magnets cost more, grip less and need child-safety care.
- **Plain node**: reference only.

Hinge clips start just past the hub's sleeves or magnet caps, so the hub size directly sets how much of each stick is free for clips.

Prototype plan: test proportions with silicone tubing first, then prototype the star hub and the magnetic ball side by side. Test grip, fit inside tight corners, clip clearance and how a 6-stick node feels to build.

### Angles the nodes must hold

- Wall to wall: 90°
- Wall to roof at the eaves: 135° inside (90° + pitch)
- Roof to roof at the ridge: 90° inside (180° − 2 × pitch)

## Using the 3D page

- Drag to rotate, scroll or pinch to zoom, right-drag to pan.
- Click a **stick** for its length, ends and slope. Click a **node** for every stick it connects, with each stick's angle up or down from level. These are the angles a node hub must hold.
- Click a length in the **key** to highlight every stick of that length.
- Change **dimensions** or pick a preset. The cut list, node list, panel sizes and angles all update. Switch between cm and inches.
- **View**: frame only, see-through panels or solid panels. "Lift panels off" pulls the panels away from the frame.
- Settings are remembered in the viewer's browser (localStorage key `houseframe.v1`).

### Code layout (`index.html`)

- `DEF`: the 24 sticks as `[nodeA, nodeB, role]`. The diagonal choices live here.
- `PANELS`: the 7 panels as ordered node lists (cyclic, so convex fan triangulation works).
- `model()`: computes node positions from the dimensions, stick lengths, and length groups (grouped by length rounded to 0.1 cm).
- `build()`: creates the three.js meshes. Model coordinates (x, y, z-up) map to three.js as `(x − w/2, z, −(y − l/2))`.
- `tables()`: cut list, node table, panel table and angle readout.

## Design notes and open decisions

- **Node hubs** are the hard part. Options discussed:
  1. Universal hubs with fixed holes: cheap, but limit the angles.
  2. Flexible connectors (silicone tube or ball joints): any angle, and the triangulation makes the frame rigid. Easiest for a prototype.
  3. 3D-printed custom nodes with holes at exact angles: most accurate, and can be generated by script.
- **Fewer stick lengths**: tuning proportions can merge lengths. The "Rafters = walls" preset (rise ≈ 11.18 cm) makes the rafters 15 cm, the same as the wall corners.
- **Roof overhang**: make the roof panels larger than the frame instead of extending the lattice.
- **Panel edges**: neighbouring panels meet at an angle, so bevel thick panels or set them slightly inward with a small gap.
- **Doors and windows** are cutouts in the wall panels. They don't affect the lattice.

## Suggested next steps

1. Choose the node approach and stick material (dowel, carbon rod, plastic) and its diameter.
2. Write a script that takes these dimensions (or any triangulated mesh) and outputs a cut list, one printable STL per node, and flat panel templates with clip positions.
3. Prototype with flexible connectors to check the proportions before printing custom nodes.
