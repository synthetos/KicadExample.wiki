## Starting a New Schematic
We are going to make a flat multi-sheet schematic, even if there is only one sheet. Think through your pages carefully beforehand, as it's painful to change later. Refer to this [section](#multi-sheet-schematics) for guidance.

### Create Libraries
* If you have not already, [import / create component and footprint libraries](Library-Management#starting-a-new-project-with-libs-from-a-previous-project).

### Create a new schematic
* Open the schematic (.sch) file generated when the project was created
* Place one or more sheets into the master sheet using the Place / Hierarchical Sheet command and drawing a box for each sheet. Name the sheets and filenames something literal and functional, like Main, or Power, Motor1, etc. 
  * Place a hierarchical sheet even if you think there will only be one sheet in the schematic. You might be wrong, and it makes things easier in any event.
  * Set the schematic grid to 0.050" to align with parts from the component library. Otherwise you are asking for trouble later as parts won't connect to wires.
* See this if you want to [start a new project using parts of an old schematic](#importing-schematics-from-a-previous-project)
### Design the schematic
* Place and connect components
* Associate footprints to components
  * Run CvPcb from icon to associate components to footprints
  * **TIP:** Be sure all similar components use the exact same part Label, not just something equivalent, or they will be on different lines in the BOM. For example, resistors 10K and 10 Kohm will show up as 2 different line items.
* Run ERC on the schematic
* Generate the Netlist
* Now you are ready for creating the layout

## Cloning a Project: Importing from a Previous Project
There is no way to copy and paste in Kicad 4.0. So the best I've found is to copy pages from the source project into the target page of the new project. This is one good reason to use flat, multi-sheet schematics.
* Create the child pages that mirror the source project by using _/Place/Hierarchical Sheet_ 
* Save and close the schematic file
* Move the existing child pages that you want replace out of the way by hiding them (don't worry about the .bak files)
* Copy the source pages from the previous project into the directory and exactly rename to the target page(s)
* Re-open the schematic
* Reset the annotation by using **Annotate schematic components**:
  * `Use Entire Schematic`
  * `Reset, but do not swap any annotated multi-unit parts`
* Do the same for the *.kicad_pcb file:
  * Close the PCB editor it it's open
  * Hide the kicad_pcb file
  * Copy in and rename the source kicad_pcb file
  * Re-open the PCB editor
* Do a git commit

# General Discussion

### Multi-Sheet Schematics
Kicad does not natively support multi-sheet schematics. You need to work it manually. I found it best to build a flat schematic using the technique in the tutorial below.
- https://www.youtube.com/watch?v=CPtcPdFY_vY  - Flat - This is the way to go, IMO
- https://www.youtube.com/watch?v=XD_PaSrLKBk  - Hierarchical Schematic (for reference)

Key points from the Flat Schematic Tutorial
- Use _/Place/Hierarchical Sheet_ to create a child page
- The sheet that opens with a new schematic will become the master sheet on which all the other sheets (child sheets) will reside.  
- Create the child sheets.
  - Child sheets have gotten more flexible in 5.1. They can be renamed, moved around the main page, added and deleted as needed. But htere are still some caveats...
  - Think through how many sheets you will need and the sequence you want the refdes annotation to execute. They will be numbered internally in this order (by timestamp), and the refdes annotation will execute in this order. You can add and delete sheets later, but they will sequence in time-order regardless of how you arrange them on the master sheet.
  - Name the sheets clearly by function, e.g. Power, Main, Inputs, Motor1, and name the files so they group nicely, like LoadCell-power.sch, LoadCell-main.sch...
- Use global labels to define signals that span sheets (do not use hierarchical labels)
- When all the pages are placed you can use the Page Settings menu item from the Master sheet to propagate names and dates to all the child sheets

_In Kicad 4 when I used hierarchical schematics the pins connected using Hierarchical Labels were not showing up in the rats nests. This makes using hierarchical sheets almost worthless, as you don't know which components belong on which sheets. Perhaps this has improved in 51. Don't know.

### Refdes Optimization, Annotations and Re-Annotations
It's impossible. Other than laying out the sheets in some logical order you have very little control over what components receive what refdes. Component numbering is executed by page order and position on each page during the first annotation or any Reset of annotations. This calls for careful positioning of sub-circuits on a page if you want the refdes's to be half way rational. Diptrace is much better in this regard.

Be careful if you reset your annotation if you have already generated a PCB! The layout can get screwed up. Some observations:
- When re-annotating in eeschema:
  - `Use the entire schematic`
  - `Reset, but do not swap any annotated multi-unit parts`
  - `Sort components by X position`
  - `Use first free number in schematic` 
- When importing the netlist be sure to import by Timestamp if you have re-annotated, not by Component (which is the default). It's also helpful to Change Footprint, and Delete Extra Footprints. **WARNING: If you have added static vias according to the method on the Layout page do NOT Delete Extra Footprints or you will lose all the vias.**
- Some copper areas might become un-attached to a net that is described as a component/pad. This can be avoided by Labeling the net instead of letting it be defined by the refdes number.
- It's a good idea to run DRC on the PCB after importing a re-annotated netlist.
- My convention for DNI (do-not-install) parts is to put DNI in the part value, e.g. '0.01uF DNI' so that these end up as a different line item when the BOM is generated.

### Test Points
I have not seen a good way to do test points natively, so I made Test_Point components in _Connector.lib and footprints in _connector.pretty (derived from the measurement point footprints). 
- "TT" parts are defined as top-side test points, and "TB" as bottom side, since I often put test points for the same signal on both layers. This makes the refdes numbering a bit more sane. It also allows the bottom-side footprint to put the part on the bottom by default, saving a layout step. 
- The top and bottom footprints have the REF** invisible and the Value mapped to the top and bottom silk, respectively. This way you can label the test point in the schematic and have that label appear on the board silks. It also makes these labels persistent through annotation resets - which they are not if you simply rename the TT and TB references manually on the PCB layout.
- When placing test points in the schematic and setting the Value to the silk you want you must uncheck the Invisible box for some reason. I'm not sure why this doesn't just get set by the properties in the component itself. 
- When making test point footprints remember to disable solder paste mask (F.Paste or B.Paste) or these will get solder. Leave the F.Mask and B.Mask settings alone (default) so the part gets a hole in the solder mask.

### Tips
- I like to set page sizes to B (11" x 17") in Page Settings
- Within a page it's easy to copy a block to duplicate a circuit. This does not work across pages, nor does copy and paste. You can I duplicate pages by deleting the old target file and making a copy of the source file with the target name - e.g. copy gQuadratic-Motor1.sch to gQuadratic-Motor2.sch. This is best done before annotation. If done after the new page will need to be re-annotated (or the entire schematic).
- Make sure Values are consistent so the BOM is sane. use consistent labels or parts will create multiple BOM lines: 
  - Don't mix **uF** and **uf** or parts won't group
  - Don't mix spaces, e.g. 0.1uF and 0.1 uF
  - Don't label some caps 10uF 6.3v and some just 10uF. Pick one
  - Label resistance values with a suffix, e.g. 10K or 150R. Don't forget the R
