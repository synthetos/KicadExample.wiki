_This page has been selectively updated for Kicad 5, but some of the sections may still refer to Kicad 4 until I've had a chance to go through the entire thing._
 
Kicad 4 library management is challenging (general consensus). The component and footprint libs are reasonably well organized but are fetched directly from Github, meaning that there is no guarantee that will not change on you at some later time. So it's important to manage your own libraries, or at least archive what you used in a project.

It's best to watch these video tutorials from the [Getting To Blinky 4.0](https://www.youtube.com/playlist?list=PLy2022BX6Eso532xqrUxDT1u2p4VVsg-q) series first:
- [Creating Schematic Symbols (#2)](https://www.youtube.com/watch?v=EJJXThcSyKo&list=PLy2022BX6Eso532xqrUxDT1u2p4VVsg-q&index=2)
- [Library Setup and Part Association (#4)](https://www.youtube.com/watch?v=qD9DvoVZpkk&list=PLy2022BX6Eso532xqrUxDT1u2p4VVsg-q&index=4)
- [Creating a new Library and Footprint (#5)](https://www.youtube.com/watch?v=4HXUqu0HlHM&list=PLy2022BX6Eso532xqrUxDT1u2p4VVsg-q&index=5)

## My Q&D Library Management Scheme
In short it consists of:
- Create 3 component libs and 3 corresponding footprint libs.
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
I also use global libs - these are the same active/passive/connector, but with double underscore in the name. These are located in my personal 'global kicad' directory (e.g. /Projects/Kicad), and NOT in the Kicad libraries provided at installation (/Libraries/Applications/Kicad on the mac) some other directory. 

These are useful if you want to transfer components from one project to another, want to to 'register' your local components for use in other projects, or want to keep a set of common components for use across projects. Components can be exported from a source project to a global lib, then imported from the global lib to the local lib.

There are some problems with this approach. Project parts often go through different revisions, and you may not want these revisions 'back ported' to older projects should they be re-opened. If you use the global approach it's a good idea to always make an _archive library set so you have the original revisions. I find this a pain, so I just import all components into the local libs. The globals are still useful for transferring components between projects, however.

## Steps

### Setup Libraries
- Setup libraries and footprints if not already in existence
  - Create new footprint library (or use existing lib)
  - Add new library to libraries (global)
    - Preferences / Footprint Libraries Manager
    - Preferences / Footprint Libraries Wizard
  - Select active library (leftmost book icon)
  - Create footprint(s) and save them

### Create or Clone a new Symbol (Component) 
Create a new symbol from an existing symbol in a different library
- Open symbol editor and select an existing symbol in some library
- Save As into your target library
- Open the target library and edit the symbol
- Edit and save
  - **IMPORTANT** When placing pins in a component use 0.050 grid. Most parts are laid out this way (and all mine are, or should be). Otherwise you might not be able to wire them up once you place the component onto the schematic - since the grids may not align. It's also important to set the schematic grid tom 0.050 as well, so the parts fit. 
- If you created a new library you must register the library – Preferences / Component Libraries

### Create / Copy Footprint
- Creating a new footprint from an existing footprint in some other library. There is no easy way to do this I have found. This works reasonably well
  - Open footprint browser and find a starting footprint. Remember the lib and the part name
  - Open the source library as the active library
  - Use “Load Footprint From Library”, “List All” and find that same footprint
  - Change the active library from the source library to your target library.
  - Edit Properties of the footprint for your name and other relevant info
    - You may need to change (edit) the name of the component, or placing it in the schematic will find the original (unmodified, wrong) component in the parent library due to the search path finding the original library first
  - Save the footprint to your library
  - Now change it and keep saving.
    - **IMPORTANT** When placing pins in a component use 0.050 grid or you might not be able to wire them up once you place the component onto the schematic (if the grids don’t align).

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
- Install Component Libraries
  - From Eeschama Open /Tools/Library Editor
  - In `Component library Files` add _Active.lib, then _Passive.lib, then _Connector.lib
  - If you have global libraries it's a good idea to also register the global component libs at this point 
  - Close the library editor when done
- Install Footprint Libraries
  - From Eeschema (or elsewhere) Open Footprint Editor (Green 6 pin DIP icon with a pencil)
  - Open Preferences/Footprint Libraries Manager
  - Select Project Specific Libraries
  - Select Append With Wizard
    - Navigate to the footprint libraries (.pretty) in the ProjectLibrary directory
    - Multi-Select all four libs (including the _Archive lib if it exists)
    - Select for local project only (not global)
  - It's also a good idea at this point to register your global footprint libs
  - Close the footprint editor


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
