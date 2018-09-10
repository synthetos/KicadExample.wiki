### Starting a New Layout
- Open layout (PCBnew)
- Create a board outline and origins for output files (this example assumes (0,0) is lower left corner of board)
  - Set grid to 0.100 (maximum)
  - Zoom out so you can see the entire page
  - Chose a lower left zero point on the page such that the board will fit nicely in the page and will be roughly centered once the board outline is drawn
  - Chose the starting location to be convenient integers (e.g. 3,6). This will make coordinate translations easier.
  - Draw the board outline starting from the zero point using the Edge Cuts layer and dotted line tool. Reduce grid size if necessary. The outline can be adjusted later, but you don't want to move the zero if you can avoid it.
  - Place Layer Alignment Target (large crosshairs) on the zero point
    - Make this smaller and thinner as it is counted in OSHpark's $ calculations
  - Place Origin Point for Drill and Place Files (small crosshairs) on the zero point
  - In `Dimensions/Pads Mask Clearance` set the following values
    - Solder mask clearance 0.003 inches
    - Solder mask min width 0.001 inches
    - Solder paste clearance -0.001 inches
- Read the netlist using the `NET` toolbar icon. The settings I use are:
  - Footprint Selection = Timestamp
  - Exchange Footprint = Change (required to propagate changes to the schematic)
  - Unconnected Tracks = Delete or Keep
  - Extra Footprints = **Keep** (or you will lose you stitched vias)
  - Single Pad Nets - Delete or Keep
- Spread out components – Use Footprint mode, right click, spread out components. This is hard to get. I finally managed to get it by using Default canvas, doing a block around all components, then keep trying to get Global Block and Move Operations to appear. This could be a LOT better.

### Warnings and Frustrations
- **DRC ignores unconnected net ratnest lines** if a plane exists that links these potentials. Example: a ground via from a decoupling cap was not connected to ground. It had a rat nest line but did not show up in the DRC unconnected nets. You can connect these pads if you want to get rid of the rat's nest lines, but either way has no effect on DRC unconnected nets.
- **Running the same trace on different layers** will delete one of the traces. I used 2 vias to feed power to a stepper driver - both connected on the TOP layer and the PWR layer. When you draw the second track it deletes the first one. Workaround is to draw the power layer track (which is in a power plane) through a different path than the top track. I suspect this is a variant of the plane-connected ratnest behavior, above. 
- **Some default footprints fail DRC** with a pad-near-pad error. 0.65mm pitch TSSOP's have this problem. To fix change Design Rules > Net Class Editor > Default - Clearance from 0.008 to 0.00785. You must enter CR and hit OK for this to stick. If it still fails reduce the number. See here for an explanation: https://forum.kicad.info/t/pad-near-pad-error-in-drc/192

### Open GL Canvas
I generally use the OpenGL canvas for everything. The Open GL canvas is still in development and there is a lot of back and forth on the forum about how it should evolve and when it will be ready. Here are a few useful tips from the forum.
- "There is no 'Delete Whole Trace'" function. There is - sort of. Leave Route mode and go back to arrow mode. Select one of the segments and hit `i` to highlight the trace or 'u' to highlight the entire net. Now you can delete it with a single DELETE (which is fn-DELETE on my mac). Alternately you can right click, Select, Copper Connection to get the trace.
- The OpenGL canvas does not support dragging a footprint with all the traces attached. Only move. You need to switch back to the default canvas to do this.
- You can remap the function keys to something that works to make this easier
- Many things don't work and fail silently when in Trace Routing mode. For example Find Component (the little magnifying glass)

### Changing Footprints
If you change a footprint in the footprint editor, re-generate the netlist, then re-import the netlist with the Change footprint option the new footprint(s) does not appear. Instead you must now do this:
- Right-click the footprint
- Select Properties
- Select Change Footprint(s)
- Select one of the Options (you can update the entire board with the last option)
- Hit `Apply`

### Thermal Vias and Plane Stitching
- You can do under-part thermal vias by defining multiple small pads in the footprint, e.g. a 5x5 array of #4 pads on a TO-252 footprint. Squares of 0.050" or 0.045" work well. These can be placed in a square grid to eliminate spaces between the pads.

- Here's a nice way to do via stitching. **Note: Once you have placed vias if you read a netlist you must make sure to Keep Extra Footprints. Otherwise you will lose all the vias you just placed.** 
  - https://forum.kicad.info/t/protip-nicer-via-stitching/1103
  - https://www.youtube.com/watch?v=Hp5ngKtl7S4

- I have created a static via as described in the above forum in _Connectors.pretty, Static_Via_0.013. The following instructions are slightly different than the forum post
  - Open the static via in the footprint editor (this loads it into the cache)
  - Set grid to 0.100 or 0.050 or 0.025
  - Select the copper zone and remember the net name, e.g. GND or +3V3. You will have to type this in later.
  - Place the footprint using the top menu: Place / Footprint
  - Click to insert it at some useful location, and select the static via and hit return
  - Select the pad and assign it to the Net name for the copper plane
  - From this point on you can select it and ControlD to duplicate for the next via
  - Connecting the vias to one of the plane nets will get rid of the ratlines, but is not strictly necessary
  - Do a DRC afterwards to clean up any traces you collided with
  - **NOTE: From this point on you must Keep Extra Footprints when importing a netlist or you will lose all the vias - connected or not**

### Fiducials
There is no native fiducial in Kicad (that I know of).
- I created a top-side fiducial component and a 0.040" top-side fiducial footprint in the Connector libraries. Place 3 of these in the schematic and the layout. 
- A fiducial in a copper pour may require an additional pour to clear sufficient space around the fiducial mark (Most copper pours have smaller net clearance than the 0.020" the fiducial needs). Draw a copper plane immediately around the fiducial. It must be at least large enough so it will fill, which is 0.120" for an 0.040" fiducial with an 0.020" clearance ring (i.e. an additional 0.020" around the clearance ring). Set Clearance to 0.020", Minimum Width to 0.001", and Priority 1 higher than the plane it's resting on. Also, setting 32 segments makes a nicer ring.

### Design Rule Checks
Common issues that can occur during design rule checks
- Adjacent copper planes cannot be closer than the global clearance value (which I set to 0.007"). Laying out copper planes on 0.010 grid meets this constraint (beware of diagonals).
- Pad-near-pad occurs on some footprints, like fine pitch QFNs. Fix this in the footprint editor by setting Local Clearance Values / Pad Clearance to something smaller. QFN default is 0.19mm. I dropped to 0.12mm.
- Unexplained Track-near-pad? Check that the schematic is not messed up in that spot.

### Importing Designs Into Kicad
Ideally there would be a tool for importing and converting a foreign schematics and layouts into Kicad. There is one for Eagle and also some chatter about Altium:
- https://forum.kicad.info/t/kicad-import-formats-esp-eagle/363/9
- https://forum.kicad.info/t/import-altium-files-into-kicad/296

But since I'm the only person in North America using Diptrace I have to do this manually by reconstructing the schematic (not a bad idea in any case), and re-placing and routing a new board. These are my notes on that process.

- To place a component in an exact location use `Properties`, instead of `Move Exactly`.  Move Exactly does not support absolute moves, only relative. 
- Translating component coordinates to exact locations is difficult because the Kicad coordinate system is fixed and cannot be re-zeroed or offset to a working zero (which is what we do ALL THE TIME in CNC. Duh). Zero (0,0) is in the upper left corner, off the page, and Y increasing as it goes down. Here's a workaround.
  - Create the board outline first. Locate your "virtual zero" (say, lower right corner of board outline) on an exact integer, like (4.000, 4.000). Something large enough to accommodate X and Y of the board and keep it on the page.
  - Open a spreadsheet which you use to apply offsets. Enter your coords and read off the Kicad coords
  - Position the part close to where you want it, and nudge with arrows to get it exactly located using the XY position in lower toolbar
  - Be warned, component centers in the footprints may not be identical to the parts from the earlier project. See [Create Footprint](Library%20Management#create--copy-footprint) in Library Management
