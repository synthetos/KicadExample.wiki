_This page has been selectively updated for Kicad 5.1, but some of the sections may still refer to Kicad 4 until I've had a chance to go through the entire thing._
 
Kicad 5.1 library management is significantly easier than 4 (general consensus). 'components' are now 'symbols' and 'footprints' are still 'footprints'. Libs are reasonably well organized are not directly fetched from Github, meaning that (unlike in 4) they will not change on you at some later time. So it's less important to manage your own libraries, but there are still advantages for customizing symbols and footprints, and for archival.

You might want to watch the library management video tutorials from the Getting To Blinky 5. I skipped them this time.

## My Q&D Library Management Scheme
In short it consists of:
- Create 3 symbol libs and 3 corresponding footprint libs.
  - _Active
  - _Passive (which includes all varieties of diodes, as well)
  - _Connector
- Create these at the project level (i.e. not global) in the `ProjectLibrary` subdirectory:
  - `ProjectLibrary/_Active.lib`
  - `ProjectLibrary/_Passive.lib`
  - `ProjectLibrary/_Connector.lib`
  - `ProjectLibrary/_Active.pretty/`
  - `ProjectLibrary/_Passive.pretty/`
  - `ProjectLibrary/_Connector.pretty/`
- Rely on the project's github repo for revision management for the project as well as it's libraries. This way each project has completely self-contained libraries with no external dependencies or risks of things changing outside the project.
- At the end of the project you can optionally generate a footprint archive. `_Archive.pretty`

### Global Libraries
I sometimes also use global libs - these are the same active/passive/connector, but with double underscore in the name. These are located in my personal 'global kicad' directory (e.g. /Projects/Kicad), and NOT in the Kicad libraries provided at installation (/Libraries/Applications/Kicad on the mac) some other directory. 

These are useful if you want to transfer components from one project to another, want to to 'register' your local components for use in other projects, or want to keep a set of common components for use across projects. Components can be exported from a source project to a global lib, then imported from the global lib to the local lib.

There are some problems with this approach. Project parts often go through different revisions, and you may not want these revisions 'back ported' to older projects should they be re-opened. If you use the global approach it's a good idea to always make an _archive library set so you have the original revisions. I find this a pain, so I just import all components into the local libs. The globals are still useful for transferring components between projects, however.

## Steps

### Symbol Libraries
- Open `Tools/Symbol Library Editor` from Schematic editor
  - Open `Preferences/Manage Symbol Libraries`
    - From `Project Specific Libraries`
      - Add Nickname _Active and navigate to `/ProjectLibraries/_Active.lib`
      - do the same for _Passive
      - do the same for _Connector
    - Optionally add any global libs using the `Global Libraries` tab
  - Click OK to save and exit

### Footprint Libraries
- Open Footprint Editor (using the little 6 pin DIP symbol from Schematic toolbar)
  - Open `Preferences/Manage Footprint Libraries`
    - From `Project Specific Libraries`
      - Add Nickname _Active and navigate Library Path to `/ProjectLibraries/_Active.Pretty`
      - do the same for _Passive
      - do the same for _Connector
    - Optionally add any global libs using the `Global Libraries` tab

### Create or Clone a new Symbol 
To create a new symbol from an existing symbol in a different library
- Open symbol editor and select an existing symbol in some library
- Save As into your target library
- Open the target library and edit the symbol
- Edit and save
  - **IMPORTANT** When placing pins in a component use 0.050 grid. Most parts are laid out this way (and all mine are, or should be). Otherwise you might not be able to wire them up once you place the component onto the schematic - since the grids may not align. It's also important to set the schematic grid tom 0.050 as well, so the parts fit. 
- If you created a new library you must register the library – Preferences / Component Libraries

### Create / Copy Footprint
Works the same as copying symbols (above), except from the Footprint Editor

### Archive Footprints
- Be sure `/ProjectLibrary/_Archive` does not exist or you may have a write error
- Invoke `File/Archive Footprints`  
  - Select `Create Library and Archive Footprints`
  - Browse to `ProjectLibrary`
  - Name `Library Folder` `_Archive`
  - Hit `OK`

## Starting a New Project with Libs from a Previous Project 
- Create or copy /ProjectLibrary directory under the main directory
  - The directory will look something like this: `/YourProject/ProjectLibrary`
  - Copy in the entire ProjectLibrary directory from the project you want to import. Don't worry about .bak or .bck files
  - If you don't have a previous project use this one, as it has all the libs but a minimum number of components, and has some you will probably want - like resistors, capacitors, fiducials, test points, etc.
- Open the .sch file to get better access to the library tools (in eeschema)
- Install Symbol and Footprint Libraries as above.

## Moving Parts Between Projects
I found the easiest way to do this is to use the global libs as an exchange. Publish a component or footprint into the global from one project, then pick it up and either use it directly from the global lib, or pull it into the local lib. If you pull, you need to change something - anything - or it will not allow you to save the component. Also, this means both projects need to have the global libraries registered.

## Sources for Libraries and Parts 
### SnapEDA - Lots of Useful Parts and Footprints
https://www.snapeda.com/home/

To Import
1. Download the .mod file into your own library landing area (that won't get clobbered by a Kicad update)
2. Go to PcbNew and open the footprint editor. Open the library into which you want to import the new footprint
3. From menu: File / Load Footprint / Import Footprint from File
4. Select the .mod file your just downloaded.
5. Save the footprint to that library

https://www.reddit.com/r/KiCad/comments/2em0ub/is_there_a_way_to_convert_the_mod_files_to_pretty/

### Sparkfun KiCad Libraries
https://github.com/sparkfun/SparkFun-KiCad-Libraries

Has some good solder jumpers and other parts

### Other useful libraries
- http://search.samacsys.com/search.html?searchString=HDMI&source=63&country=GB&language=en
- https://github.com/sharebrained/library-kicad
