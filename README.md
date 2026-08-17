# Home Layout Planner

A single-page browser tool for trying furniture layouts on a two-floor plan.
No install, no accounts, no build step — one self-contained HTML file.

**Open it:** https://woodruffrb.github.io/home-layout-planner/

## Using it

- **Both floors** show side by side by default; switch to one at a time in the
  left rail.
- **Drag** any piece to move it. The corner handle resizes. `R` rotates 15°,
  arrow keys nudge, `Del` removes, `Ctrl`+`D` duplicates.
- **Draw** a new piece with the Rectangle or Circle tool, then type exact
  dimensions in the panel — or skip the mouse and add one by typing its size
  in inches.
- **Layers** in the left rail turn walls, doors and windows, built-ins, stairs
  and room names on and off.
- Anything overlapping a wall outlines in red.

## Saving and sharing

Your layout saves in your own browser as you go, and **Save** stores it
straight away. That copy is local to your machine — it is not shared.

To send a layout to someone else, press **Copy share link**. The entire layout
is packed into the URL, so they just open the link and see exactly what you
see. They can then edit and send one back. Nothing is uploaded anywhere.

**Export file** / **Import file** do the same thing via a `.json` file if you
would rather keep versions around.

## Notes

The floor plan geometry is baked into `index.html`. Room dimensions were taken
from a measured floor plan and agree with the printed room sizes to within
about 1%. Wall heights, the garage and the kitchen island sizes are estimates —
see the fuller notes kept with the source CAD model.

This is a planning aid, not a construction document. Measure the real wall
before buying furniture that only just fits.
