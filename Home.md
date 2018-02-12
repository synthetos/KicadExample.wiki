This wiki records things I figured out as I learned Kicad. It's meant as a tutorial and a refresher - mostly it's the things I forget or took too long to hunt down in the first place. All notes refer to Kicad 4.0.4-stable running on OSX 10.10.5 with a retina display on the main screen and a large external screen.

### Useful Stuff To Know Right Up Front
- Use ? to find hotkeys
- Use middle click (scroll wheel) to drag screen around for navigation
- The OpenGL canvas is best for routing as it does constraint routing (Default does not). 
  - The Default Canvas shows component spacing tolerances, so it's good for placing components
  - Cairo crashes my machine so I don't use it.

### Some Warnings and Gotchas
- Annotations: Be very careful if you reset your annotation if you have already generated a PCB! It can get royally screwed up. When importing the netlist be sure to import by timestamp if you have re-annotated, not refdes (which is the default). Also, you want to Delete Extra Footprints or you may end up with extra parts with the same refdes.
- When placing pins in a component use 0.050 grid or you might not be able to wire them up once you place the component onto the schematic (if the grids don’t align).
- Kicad does odd things on occasion, so be sure you save often. Things I have seen:
  - Switching Canvas to Cairo almost always crashes
  - Infinite Mac beachballs that never quit. Requires a hard kill. It will often beachball if you scroll way out (to make a small layout) when trying to move a group. 
  - The grouping box goes crazy and jumps to a random part of he screen. Restart to fix.
- Things that don't work, or work inconsistently. This could be operator error as I may be in the wrong mode.
  - `W` does not change track width
- Window Management for multi-screen operation. If you spread out the windows across multiple screens, then revert to a single screen Kicad will not "collect" the windows back onto the single screen.

