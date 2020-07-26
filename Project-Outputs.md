## Generating Outputs and Finishing Up
Some useful tutorials:
- Generating Gerbers and Drill File https://www.youtube.com/watch?v=4PnY2IUQ2Tg
- Generating a BOM https://contextualelectronics.com/learning/generating-bills-of-material-in-kicad-4-0/

### Checklist
- [x] Make sure the layout has copper planes filled (B)
- [x] Check for 3 unobstructed top-side fiducials
- [x] Check Layer Alignment target and Drill / Place file targets correctly located (lower left zero)
- [x] Do you have all the [test points](Schematics-(eeschema)#test-points) you need?
  - All power rails, ground, frame ground
  - All inputs and outputs
  - Communications pins - USB, serial IO, I2C, SPI
  - JTAG programming pins
- [x] Do you like all your silks?
- [x] Board number and revision level silk is correct
- [x] Graphics are in place
- [x] Update /File/Page Settings with current date and confirm it's the correct revision (do this for both the schematics and the layout files) 
- [x] Run DRC one last time (this also ensures all copper planes are filled)
- [x] Close and save all files (schematic, layout, any of the editors or helpers, Excel sheets, part data sheets or other related files). Collect all Kicad windows back to the main screen before closing (and committing).
- [x] If you are running Kicad on multiple screens [gather windows](KicadExample/wiki#multi-screen-window-management-is-broken). Otherwise anyone (or you!) opening this commit later may have problems with the windows being "lost'. If you are only using Kicad on a single screen this is not necessary.
  - Open Schematic file 
    - Resize and move main schematic window to main screen - check the following buttons:
    - Page Settings (button)
    - Symbol Editor (button)
    - Symbol Library Browser (button)
    - Footprint Editor (button)
    - Annotate Schemantic (button)
    - Assign Footprints (button)
    - Netlist (button)
    - Any other buttons you may have used
    - Save and close
  - Open Layout and do the same for:
    - Main layout window - and the buttons:
    - Board Setup (button)
    - Netlist (button)
    - DRC Control (the little bug button)
    - Save and close
- [x] Make sure all Kicad files are closed, including the main project file. 
  - Do a semi-final git commit - this is just the design, not the output files yet
- [x] Re-open the schematic and layout files to continue



### PDF files
These are placed in the `ProjectOutputs` directory, or in the ProjectOtherFiles if you don;t want to send these to fab. (my conventions)<br>
- Naming conventions
   - PROJECTNAME_revA_schematics.pdf
   - PROJECTNAME_revA_layout.pdf
- Print the schematic as a PDF and name the file with the appropriate revision. You may need to set that page size from A4 to US letter.
- Print the layout file as a PDF:
  - Print all copper layers, paste, silk, mask and edge
  - Optionally increase scale. 1.4 is good for a 4.25" board, 2.0 if smaller
  - Other options
    - Default pen size 0.001"
    - Real drill
    - 1 page per layer
  - Page Options - Set to US Letter, Format for any printer
- Check the PDFs before committing

### Fabrication Files  Gerbers, Drill and Position Files
These are placed in the `ProjectOutputs` directory (my convention). <br>
_Tip: If you are making a revision of an existing project you can delete all gerber, drill & pnp files (.gbr, .drl, .pos) in ProjectOutputs to ensure old files with different names don't make it into the current revision. (You can always get them back using git)._

To generate Gerbers and Drill File:
- Make sure the layout has copper planes filled (B)
- In Kicad 5.1 use the Board Setup button located in the next leftmost button in the top toolbar (used to be `Dimensions/Pads Mask Clearance`). Select `Design Rules/Solder Mask / Paste`.  Set or confirm the following values
  - Solder mask clearance 3 mils
  - Solder mask min width 1 mils
  - Solder paste clearance -1 mils
  - Solder paste ration clearnace 0.0000000 %
- Use the `File/Plot` menu item to export gerbers
- Set `Output Directory` to ProjectOutputs/ (or create it first and set it). Can use relative path.
- Select layers - these may be set correctly by default:
  - Copper layers `.Cu` (2x or 4x)
  - Paste layers `.Paste` (2x)
  - Silk layers `.SilkS` (2x)
  - Mask layers `.Mask` (2x)
  - Edge.Cuts `Edge.Cuts` (1x)
- Options - most are off, set as:
  - Plot Footprint Values - ON (to capture test point values)
  - Plot Footprint References - OFF
  - Exclude PCB edge layer from other layers - ON
  - Exclude pads from silkscreen - ON
- Generate and review outputs
  - Browse to `ProjectOutputs` directory in top of dialog box (accept relative path)
  - Hit `Plot`
- Generate Drill file
  - Hit `Generate Drill File` (or alternately `Open File / Fabrication Outputs / Drill File` from the main tab bar)
  - Default options should be OK - But suppress leading zeroes
  - Hit Drill File
- Generate Pick and Place position file (pos)
  - Select `File/Fabrication Outputs`
  - Select `Footprint Position (.pos) File`
    - Output directory: ProjectOutputs/
    - CSV
    - Inches
    - Single file for board
  - Hit `OK`. It will silently create a PROJECTNAME-all-pos.csv file
  - Hit `Close` to exit

### BOM
- BOM
  - Select `File/Fabrication Outputs/BOM`
  - Navigate to `ProjectPtherFIles`
  - Use the default name (e.g. `PROJECTNAME-BOM.csv`)
  - Hit `SAVE`
  - Notes:
     - If you use the raw Kicad BOM output, `filename.csv` actually uses semicolons as delimiters, so it must be IMPORTed into Excel as a text file. Also, the refdes's are in some random order.
     - This was such a pain that I wrote BOM-cleaner.py to pre-process the BOM for import to Excel (requires Python 3). The cooked output can be opened in Excel as a CSV, and the component refdes's have all been sorted properly (a major pain otherwise). You will need to change the filenames at the top of the script to work with your setup and project files. 
     - Note that some identical components may end up on different BOM lines if the Values had any differences. For example, C4 and C14 (0402 0.01u**F**) is a different BOM line than C5, C9, C36, C41, 0402 0.01u**f** caps. Careful.
     - Note that line items are not sorted in any useful way.

### Finishing Up
- Review the Gerbers for sanity (Gerber Viewer is found in main in project window - Single Click!)
  - This program is quirky - It runs very slowly - scroll wheel scaling is sluggish.
  - Open the top copper layer. You can open all the layers (multi-select), but it takes a long time before they are read in
- Save and close any open Kicad files
- Do the final commit
- Tag the commit with the revision - e.g. `revH.v01.Fab`
- Push the commit and tag to Origin
