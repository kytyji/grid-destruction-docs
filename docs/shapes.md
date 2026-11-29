# Curved and shaped walls

A wall does not have to be a flat rectangle. It can bend into an arc, and it can take any outline: a gable under a
pitched roof, an arch-headed wall, a truncated one. Both are set per wall in the **Details** panel under
**Wall → Shape**, and both break, hold up and replicate like any other wall.

## Curved walls

1. Select a wall and set **Arc Radius Cm**. This is the radius of the wall's middle surface.
    - **Positive:** the front (the side the X arrow points to) is convex, like an outside corner or a round tower.
    - **Negative:** the front is concave, like the inside of a bay.
    - **0:** flat.
2. Optional: set **Arc Angle Deg**. With an angle, the width is |radius| × angle, fitted to whole cells. With 0, the
   width comes from **Wall Size** (or the wall's mesh) and the angle follows from it.
3. **Resolved Arc Angle Deg** shows the angle the built wall really sweeps after the fit to whole cells.

The radius must be at least the wall's thickness. A smaller one leaves the wall flat, and the Output Log says why.

Everything that happens to a flat wall happens along the curve: craters and holes, blasts, rebar, debris, dust,
rubble and collapses. A curved wall joins flat and curved neighbours at its ends, so a rounded corner between two
straight walls holds and falls as one building.

### Bending in the viewport

Select the wall. An **orange point** in the middle of its face is the bend handle, with the current radius and angle
next to it (`flat` on a straight wall). Drag it to bend the wall, or to change how much it is bent. The wall keeps
its length and its middle. Every drag is one Ctrl+Z. The yellow width handle of a curved wall changes its angle,
and its left end stays put.

The green and cyan build arrows of a curved wall sit at its real ends and continue it along the curve:

- a copy continues the same arc, so a few clicks make a ring;
- a flat piece from a kit continues straight on from the arc's end;
- a corner turns 90° from the arc's end.

## Shaped walls (outlines)

1. Select a wall and tick **Shape With Outline**. An **Outline Spline** appears on the wall's front as its
   rectangle.
2. Select **Outline Spline** in the components list and edit its points in the viewport: drag a point, Alt-drag to
   add one, right-click a point for more. A **Curve** point makes an arch.
3. Every edit is applied to the wall at once. Cells outside the outline do not exist, and the edge draws straight
   or smooth, not as steps of cells.

Untick **Shape With Outline** to get the rectangle back.

On a curved wall the outline lies on the wall unrolled flat, so the same points work on a bent wall.

**Roofs on gables.** A floor slab or roof whose face rests on a sloped edge of an outline, under 45°, is held up by
it, and falls when the gable below gives way. A steeper edge holds a slab only through its other joints.

## Wall pieces with a shape

A **Grid Wall Variant** has the same fields under **Variant → Shape**: **Arc Radius Cm**, **Arc Angle Deg** and
**Outline Cm** (the outline's points in cm from the piece's bottom-left corner). A kit can mix curved, shaped and
flat pieces. A plain copy made with a build arrow keeps the bend and drops the outline.

## In the showcase level

The showcase level that ships with the plugin has a row of shapes: a curved facade, a rounded corner, a gable, a
round-headed wall and an arched door. Each has a label.

## Edges and shading

The cap along a slanted or curved part of an outline is unwrapped along the outline, so brick courses and grain
follow an arch or a slope. Vertical and horizontal parts look exactly like a rectangular wall's. **Cap UV Mode**
(under **Wall → Shape**) chooses how: **Along Outline** (default), **Across Outline** (the texture turned 90°) or
**Rectangle** (as before 1.3).

A slope or an arch's crown counts as the wall's top edge: untick **Top** under **Cap Edges** and it is left open,
like the top of a rectangular wall.

Edges are shaded with weighted normals, as in hard-surface modelling tools: a large face stays flat right up to its
edge, and an edge turns smoothly where its pieces meet at less than **Edge Smoothing Angle Deg** (45 by default, on
the surface material entry). An arch is smooth, a gable's ridge stays sharp. Tick **Legacy Normals** on the wall's
mesh component to compare with the shading before 1.3.

## Limits

- One outline per wall, with no holes in it. Use **Openings** for holes; an arched door runs in from the floor.
- On a curved wall an outline cuts the shape, but its sloped edges do not hold slabs yet.
- A cell is still square for damage. The thin sliver along a slanted edge is drawn but cannot be hit.
- The debug cell view draws a curved wall flat.
