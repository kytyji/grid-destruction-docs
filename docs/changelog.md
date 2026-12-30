# Changelog

## 1.4.0 (coming soon)

**Mesh walls**

- Turn a mesh you already have into a destructible wall: select it in the level, right-click, **Make Destructible
  Wall**. The intact wall keeps the mesh's own look, and it breaks along uneven pieces instead of squares.
- Panels, doors and slabs break from the front; crates, columns and furniture can break from every side.
- Each material breaks its own way: boards splinter, bricks part along their mortar, metal tears and bends, window
  glass cracks from where it is first hit.
- Mesh walls and grid walls hold each other up, take the same damage calls, and replicate the same way: the server
  decides every hit, and late joiners see the same holes.

**Also in this version**

- Marks left by shots belong to the wall and go away with the material under them.
- Saved damage works on mesh walls too.

!!! note "Not released yet"
    This is a preview of the next version. Details may change before release.

## 1.3.1

**Rubble**

- A big fallen piece falls whole for a moment, then splits in flight into big and medium parts instead of landing as
  one slab. A hard hit splits it sooner. Set it on the wall preset, section **Wall | Debris**: **Debris Piece Size Cm**
  (100; 0 keeps pieces whole), **Debris Split Delay Min** and **Max**. See
  [Surface presets](surface-presets.md#table-3-rubble).
- The parts are prepared a few at a time while the piece falls. When too many pieces fall at once, some stay whole.
- New console variables: `grid.Debris.MaxBodies` (96, rubble bodies over all walls) and `grid.Debris.PartsBudgetMs`
  (1.5, milliseconds a frame for preparing parts).

**Fixes**

- A bullet into the end of a wall thicker than 30 cm, a jamb or the side of a hole leaves a pit instead of a slit
  through the whole thickness.
- Multiplayer: a collapsing part no longer falls apart into narrow columns on clients.
- Multiplayer: the first player to join no longer sees old damage as new, with falling pieces and dust.
- Multiplayer: clients draw a wall with the thickness set on the server.
- A packaged game uses the break patterns saved with the level instead of working them out again at load.
- Single pixels of background no longer show through near damage.

!!! note "After updating from 1.3.0"
    - Open and save your levels once, so their walls carry break patterns this version can read.
    - Walls already placed keep their old rubble until you press **Apply Preset**.
    - If your game is already live, rebuild and ship the server and the client together: 1.3.0 and 1.3.1 builds
      cannot play with each other.

## 1.3.0

**Curved walls**

- A wall can bend into an arc: set a radius (positive for convex, negative for concave) and, if you like, an angle
  that sets the width. The radius must be at least the thickness; a smaller one keeps the wall flat and says why in
  the log.
- Damage, blasts, rebar, debris, dust, rubble and collapses follow the curve. Curved walls join flat and curved
  neighbours, so rounded corners, bays and towers hold and fall as one building.
- An orange bend handle in the viewport bends a wall by dragging and shows its radius and angle. Build arrows on a
  curved wall continue it along the curve.

**Shaped walls**

- Any outline, drawn with a spline on the wall: gables, arch-headed and truncated walls. The edge draws straight or
  smooth instead of in steps of cells.
- A roof or floor slab resting on a sloped edge (under 45°) is held up by it.

**Edges**

- Caps on arches and slopes are unwrapped along the outline: brick courses follow the curve instead of turning in
  patches. **Cap UV Mode** on the wall picks along the outline, across it, or the old mapping.
- A slope or an arch's crown follows the wall's **Top** cap flag, like a rectangle's top edge.
- The texture on caps and hole rims no longer flips from cell to cell on some slopes (tangents follow the UV).
- Weighted normals on the edges of walls and holes: large faces stay flat to their edges, arches shade smoothly, sharp
  corners (under 45°) stay sharp. **Legacy Normals** on the wall's mesh component brings back the old shading for comparison.

**Wall pieces**

- Wall variants carry a bend and an outline, so kits can hold curved and shaped pieces.

**Fixes**

- **Grid Destructible Wall** is listed in the Place Actors panel again.
- A heavy hit next to a capped edge or under a shaped wall's slope no longer cuts a narrow slit down the wall: an
  edge chip goes no deeper than the wall is thick.
- The sample weapons shoot along the camera's line, so a second shot into a fresh hole lands under the crosshair.
  Your own weapons are not affected.
- The showcase level has a new row of shapes.

See [Curved and shaped walls](shapes.md).

!!! note "After updating from 1.2.0"
    Flat walls behave as before; nothing in existing levels needs to change.

## 1.2.0

**Collapses**

- A building that loses its support comes down from the break outward over a few frames instead of in one long
  frame. The hole, its rubble and the wall's collision appear together, so what is seen is what blocks.
- Rubble no longer starts inside the collider of the wall it fell from, and a wall that falls whole drops its
  collision at once.
- Rubble, wall meshes and rebar are built on worker threads. On a test level with multi-storey buildings, frames
  over 100 ms during collapses fell from 114 to 42.
- A background check, after a structure settles, that no piece is left standing in the air. It only reports: a
  `HANGCHECK` warning in the log names the wall.
- New console variables: `grid.Rubble.FrameBudgetMs` (8, milliseconds a frame for showing what fell),
  `grid.Rubble.ParallelWalls` (4), `grid.Mesh.ParallelBuild` (1), `grid.HangCheck` (1).

**Fixes**

- Falling rubble keeps the damage paint of the wall it came from.
- Rebar falls with concrete that collapses after being hit; bars no longer stay in the air.
- Rubble no longer makes the navmesh rebuild while it flies.

!!! tip "Dynamic navmesh"
    With **Runtime Generation = Dynamic**, also tick **Do Fully Async Nav Data Gathering** on your RecastNavMesh
    (see [Setup → AI navigation](setup.md#ai-navigation)). Without it the engine gathers the colliders of collapsing
    walls on the game thread.

!!! note "After updating from 1.1.0"
    Rebar now appears a frame or two after the concrete around it changes.

## 1.1.0

**Rebar**

- Concrete can carry steel. Bars show in holes, in craters deeper than the cover and in chipped sides, and stay
  only while steel joins them to standing concrete.
- A grate of bars stops players and lets bullets through, on every machine including a dedicated server.
- Damage marked **Cuts Rebar** removes it and leaves short ends at the cut; a collapse takes the steel of what fell.
  In the sample the cutter and the breaching charge cut.
- A sample ribbed bar, laid in pieces so its ribs never stretch.
- One bit per cell in a byte that already replicates: no extra bandwidth.
- **Line Trace For Rebar Cut**, for weapons that have to hit the grate.

**Damage material**

- `InteriorColorMap`, `InteriorAmount` and `InteriorDepth`: the inside of a wall can have its own, darker texture.
  Off by default; on in the concrete demo instance.

!!! warning "After updating from 1.0.0"
    Walls using `GP_Concrete` now have rebar, and a hole through them blocks players until it is cut. To keep the old
    behaviour, untick `bRebar` on the preset.

## 1.0.0

First release, for Unreal Engine 5.7 and 5.8 on Win64.

**Destruction**

- Grid destruction with adaptive detail, a procedural surface and a matching
  procedural collider.
- Side erosion of caps, ends, window jambs and the bore of a hole; corners chip
  before faces dent; dents drawn in whole chips.
- Exit blowout on the far face; glancing hits leave furrows; grazing and
  ricochet response per material.
- Brittle glass that breaks in whole shards.
- Break patterns from a mask or from the wall material's own height map.

**Structure**

- Structural collapse with falling rubble weighted by the physical material.
- Joined walls: shared seams, hits that cross a joint, support only through real
  ground. Floors and ceilings that rest on walls; an overhang limit, with a
  choice of how overhangs built into a level behave.
- Layered walls whose inner faces take no blowout.

**Multiplayer**

- Server-authoritative. Only damaged cells replicate, budgeted to stay under
  the engine's limits.
- Published per-wall hash, client desync detection and automatic resend;
  `GridNetClientComponent` for an immediate resend and an on-screen net panel.
- `GridDestruction.HashCells` with its own MATCH / MISMATCH verdict;
  `GridNet.Measure` for bandwidth.
- Late-join size warning.

**Look**

- Six material presets (concrete, brick, stone, wood, metal, glass) and a thin
  concrete variant, all driven by one CSV table.
- Damage vertex channels and a wall-normalised UV set on every wall mesh.
- `M_Grid_DamageWall` damage material and two material functions for your own
  materials.
- Niagara effects and sounds per material, fired by the wall, with no Blueprint
  wiring.

**Tools**

- Walls sized in centimetres, click building, viewport handles, wall variants
  and kits, live openings, texture placement controls.
- Walls in the navmesh, with breaches walkable under a dynamic navmesh.
- Damage snapshots for pre-damaged levels and save games (beta).
- Sample wall pieces and four kits in `Variants/`, ready for the build
  arrows' right-click menu.
- A showcase level and a third-person sample character with a rifle, a breaching charge, a
  cutter and a thrown grenade.
- Blueprint integration with no dependencies (Apply Grid Damage) or through a
  GameplayTag weapon table (Notify Hit By Tag).
