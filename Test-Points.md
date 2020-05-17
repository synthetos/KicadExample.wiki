There is no native or "right way" to do test points are fiducials, so this is what I've worked out based on multiple people's Internet posts.

## Test Point Symbols and Footprints
- Use the Footprint Editor to create the following test point footprints in _Connector.pretty library
  - TestPoint_SMD_0.040_top
    - 0.040" is the bottom end of the usable size range for test points
    - You can clone (`save-as`) TestPoint_Pad_D1.0mm from the TestPoint lib as a starting point
    - Once it's in _Connector, set the pad diameter to 0.040 mils, get rid of the blue silkscreen circle, and shrink the white courtyard circle to about the diameter that the the silkscreen was.
    - Edit Footprint Properties to not show the Reference, but show the Value in the F.Silkscreen layer. The Value will be the name of the test point in the silkscreen, which make it settable in the schematic, and persistent through multiple layout netlist imports. (If you want the test point reference on the silk, set it here).
    - Set the Footprint name, Description and Keywords accordingly.
    - Set Fabrication Attributes to Surface Mount if you want the footprint the show up in the Position file, or Virtual if you do not. You want the Surface Mount setting if you intend to export the position to make a test fixture. Top-side test points tend to be Virtual, bottom side are Surface Mount for this reason. Make this one Virtual.  
  - TestPoint_SMD_0.050_top - Do the same for this mid-sized test point
  - TestPoint_SMD_0.060_top - Do the same for this somewhat larger test point
  - TestPoint_SMD_0.040_bottom
    - Do the same as the top-side version, but set the copper layer of the pad to the bottom, and set the Fabrication Attributes to Surface Mount if you intend to use the position file to export test fixture locations
   
    
- Copy a test point symbol (save as) from Connector lib to _Connector; call it TP_Top. Or just create a new symbol in _Connector.lib. 
- Set 
and TP_Bottom. Refdes is TT and TB respectively. Separating these simplifies putting test points for the same signal on both layers, and also makes the refdes numbering a bit more sane.
  - TP_Top has a default footprint of 0.040" round pad on top-side copper
  - TP_Bottom has default footprint of 0.060" round pad on bottom copper
- The test point Value mapped to that layer's silkscree in the footprint, so you can label the test point in the schematic and have that label appear on the board silks. It also makes these labels persistent through annotation resets - which they are not if you simply rename the TT and TB references manually on the PCB layout.

## Test Point Footprints and Layout
- In the _Connector footprint library  
- made Test_Point symbols in _Connector.lib and also footprints in _connector.pretty (derived from the measurement point footprints).

-  It also allows the bottom-side footprint to put the part on the bottom by default, saving a layout step.

- The top and bottom footprints have the REF** invisible and the Value mapped to the top and bottom silk, respectively. 
- When placing test points in the schematic and setting the Value to the silk you want you must uncheck the Invisible box for some reason. I'm not sure why this doesn't just get set by the properties in the component itself. 
- When making test point footprints remember to disable solder paste mask (F.Paste or B.Paste) or these will get solder. Leave the F.Mask and B.Mask settings alone (default) so the part gets a hole in the solder mask.


## Test Points in Project Outputs
You may want 
