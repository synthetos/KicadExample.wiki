There is no native or "right way" to do test points are fiducials, so this is what I've worked out based on multiple people's Internet posts.

## Test Point Symbols and Schematics
I made Test_Point symbols in _Connector.lib and also footprints in _connector.pretty (derived from the measurement point footprints).
- Test point symbols are "TT" for top-side test points, "TB" for bottom side. This simplifies putting test points for the same signal on both layers. This also makes the refdes numbering a bit more sane.
- This way you can label the test point in the schematic and have that label appear on the board silks. It also makes these labels persistent through annotation resets - which they are not if you simply rename the TT and TB references manually on the PCB layout.

## Test Point Footprints and Layout
-  It also allows the bottom-side footprint to put the part on the bottom by default, saving a layout step.

- The top and bottom footprints have the REF** invisible and the Value mapped to the top and bottom silk, respectively. 
- When placing test points in the schematic and setting the Value to the silk you want you must uncheck the Invisible box for some reason. I'm not sure why this doesn't just get set by the properties in the component itself. 
- When making test point footprints remember to disable solder paste mask (F.Paste or B.Paste) or these will get solder. Leave the F.Mask and B.Mask settings alone (default) so the part gets a hole in the solder mask.


## Test Points in Project Outputs
You may want 
