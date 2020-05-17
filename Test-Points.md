There is no native or "right way" to do test points are fiducials, so this is what I've worked out based on multiple people's Internet posts.

## Test Point Symbols and Footprints
- Use the Footprint Editor to create the following test point footprints in _Connector.pretty library
  - TestPoint_SMD_0.040_top
    - 0.040" is the bottom end of the usable size range for test points
    - Clone (`save-as`) TestPoint_Pad_D1.0mm from the TestPoint lib as a starting point
    - Once it's in _Connector.lib edit Pad Properties to set the pad diameter to 0.040 mils. Confirm that F.Mask is checked and all others are unchecked (B.Mask if making a bottom-side pad)
    - Get rid of the blue silkscreen circle, and shrink the white courtyard circle to about the diameter the silkscreen was.
    - Edit Footprint Properties to not Show the Reference, but Show the Value in the F.Silkscreen layer. The Value will be the name of the test point in the silkscreen, which make it settable in the schematic, and persistent through multiple layout netlist imports. (If you want the test point reference on the silk, set it to Show and silkscreen as well).
    - Set the Footprint name, Description and Keywords accordingly.
    - Leave Fabrication Attributes as Virtual - assuming you do not want the footprint the appear in the Position file, which is used for pick-and-place programming. If you set this to Surface Mount the pad will show up in the Position file, which is useful to export it for test fixture positions. But this is not usually our case for a top-side test point.
  - TestPoint_SMD_0.050_top - Do the same for this mid-sized test point
  - TestPoint_SMD_0.060_top - Do the same for this somewhat larger test point
  - TestPoint_SMD_0.040_bottom
    - Do the same as the top-side version, but in Pad Properties set the copper layer of the pad to the bottom and confirm B.Mask.
    - Set the silk to the bottom, and set the Fabrication Attributes to Surface Mount if you intend to use the position file to export test fixture locations
  - TestPoint_SMD_0.050_bottom - Create this one
  - TestPoint_SMD_0.060_bottom - Create this one
- At this point you should have 6 test points in _Connector.pretty - 3 top and 3 bottom
- Clone (`save-as`) a test point symbol from Connector lib to your _Connector library. Call it TP_Top
  - Edit the symbol to your liking. I use a little 'Y' symbol instead of one of the ones in Connector, shrink and move the Reference and/or Value fields. Remember, the Value field will be what shows up on the top silkscreen if you have enabled that in the footprints.  
  - Edit the Properties to show the Reference and Value fields, and not show the Footprint and Datasheet.
  - Set the footprint to your default for topside pads - I use 0.040.
  - Edit Symbol name, Description and Keywords to your liking.
- Do the same to create TP_Bottom symbol. I use 0.060 pad as the default.

### Test Points in Project Outputs
The way the above is set up, the bottom pads _SHOULD_ show up in the bottom position file, and the the top should not show up in the top file. For some reason, the bottom pads DO show up in the top position file. So this means the P&P setup must edit these out - edit out all pads with refdes TBxxx. 

If you want to prevent the test pads from getting into the position file you must change your bottom pad footprints to Virtual (from Surface Mount), get these into the layout (use Update Footprints), and re-do the position file. Kind of a hassle.

## Fiducials
There was no native fiducial in Kicad 4, but 5.1 has a bunch of them. So some of the following is outdated, but the advice on the copper pour is still relevant:
- I created a top-side fiducial component and a 0.040" top-side fiducial footprint in the Connector libraries. Place 3 of these in the schematic and the layout. 
- A fiducial in a copper pour may require an additional pour to clear sufficient space around the fiducial mark (Most copper pours have smaller net clearance than the 0.020" the fiducial needs). Draw a copper plane immediately around the fiducial. It must be at least large enough so it will fill, which is 0.120" for an 0.040" fiducial with an 0.020" clearance ring (i.e. an additional 0.020" around the clearance ring). Set Clearance to 0.020", Minimum Width to 0.001", and Priority 1 higher than the plane it's resting on. Also, setting 32 segments makes a nicer ring.
