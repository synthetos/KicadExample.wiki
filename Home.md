_Note: This wiki was originally written for Kicad 4. It is in the process of being updated to Kicad 5. There may still be some Kicad 4 in there until it's done. It assumes MacOS on the local system, but should work under Linux and Windows as well by ignoring some macisms._

This wiki isn't really about the load cell amplifier, which is a trivial circuit for converting the tiny voltages coming from this [load cell](https://www.sparkfun.com/products/13329) or similar Wheatstone bridge cells to a range that a 3v ADC can use. It's really about.... 

# Using Kicad 
This wiki records things I figured out learning Kicad. It's meant as combination tutorial, refresher, and set of checklists. All notes refer to Kicad 5.1.4 (or later) running on MacOS 10.14.x (or later) with a retina display on the main screen and a large external screen.

### Useful Stuff To Know Right Up Front
- Use ? to find hotkeys
- Delete hot key on Mac is `fn DELETE` (Kicad shows as funny X in an arrow symbol)
- Use middle click (scroll wheel) to drag screen around for navigation
- The OpenGL canvas is best for routing as it does constraint routing (Default does not). 
  - The Default Canvas shows component spacing tolerances, so it's good for placing components
  - Cairo crashes my machine so I don't use it.
- If you are new to Kicad I'd recommend watching the [Tutorials](Tutorials-and-Reference) listed, then going through the [Starting a New Project](New-Project) page.

## Some Warnings and Gotchas
Some of these are addressed elsewhere in this wiki, but here are some major annoyances and warnings.

### Use 0.050" grid for all schematic operations
When placing pins in a component use 0.050 grid or you might not be able to wire them up once you place the component onto the schematic (if the grids don’t align).

### Automatic Part Annotation 
Be very careful with the schematic annotation tool - especially if you have already generated a PCB! 
* Part annotations (refdes's) are not very flexible and are driven by hierarchical sheet create-time ordering, component location within a page, and other factors. 
* If you have multi-part components (like quad op-amps) be sure the reset using `Reset, but do not swap any annotated multi-unit parts` or you may lose your previous PCB routing.

### Importing netlist into PCB
Lessons learned:
* Be sure to import by timestamp, not refdes (which is the default)
* Use `Delete Extra Footprints` or you may end up with extra parts with the same refdes
* Careful of footprints - in some cases you have to manually re-assign footprints if a footprint has changed in the netlist import
* Items manually placed in the PCB that are not also in the schematic can also get lost, which is why there are test points, fiducials, and some specialized footprints in my default libraries. 
* Ground stitching vias can also be a problem (do you have a solution to that one?).

### Save Often
Be sure you save often** as Kicad crashes on occasion, so . Things I have seen:
* Infinite Mac beachballs that never quit. Requires a hard kill. It will often beachball if you scroll way out (to make a small layout) when trying to move a group. Careful with that scroll wheel, Eugene!
* The grouping box goes crazy and jumps to a random part of the screen. Restart to fix.
* Switching Canvas to Cairo almost always crashes

### DFW Inconsistencies
Things that don't work, or work inconsistently. This could be operator error as I may be in the wrong mode.
* `W` does not change track width

### Mac multi-screen window management is still broken in 5.1
This is an issue if you work on 2 or more screens. If you use Kicad 5.1 windows across multiple screens then revert to a single screen (e.g. laptop) Kicad will now "collect" its windows back onto the single screen, but it will not resize the window for the (presumably) smaller screen, and you cannot resize it because the lower-right corner is off-screen. If this happens the only way I found to get that window back is to:
- Select a smaller different screen resolution from System Preferences/Displays. This re-displays the window so it fits on the new screen.
- Resize the window slightly
- Save and exit Kicad
- Reset the display to the desired resolution
- Reopen Kicad

This must be done for every window that was ever expanded in the second screen, including symbol and footprint editors, annotations, symbol/footprint matching, etc. It's best to do these all at once, or better yet, manually gather all your windows to the laptop if you know you are going to unplug from the second screen.

These screen locations are also stored in the project files that commit to git, so it's a good idea to collect windows before making a major commit to save your future self and other hapless downstream users the hassle.

**Checklist for Commits**
Here are all the windows you want to open and verify are showing on the main screen:
- [x] Main project.pro window
- [x] Schematic editor (eeschema) and some children:
  - [x] Part Library Editor
  - [x] Part Library Browser
  - [x] CvPCB to associate components and footprints
- [x] PCB Editor (pcbnew)
  - [x] Footprint Editor
  - [x] Footprint Viewer
- [X] Also on the project.pro toolbar: 
  - [x] Gerber Viewer (gerbview)
  - [x] Bitmap 2 Component
  - [x] PCB Calculator
  - [x] PI Editor

**Finding Lost Windows**: If on a single screen and you can't find a window or dialog box (instructions for Mac laptop):
* A 4 finger touchpad swipe may work to find a lost window or dialog box
* If the window is "lost" on another screen go to OSX Preferences, change to a lower screen resolution, resize and close the window, then change back to your original resolution. Try opening that window again.

