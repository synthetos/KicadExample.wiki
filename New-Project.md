This page describes starting a new project. Some assumptions:
* Kicad is already installed. Refer to the tutorials if you need help installing
* Github is used for the source code repository, with a local copy of git
* A pre-existing Kicad project (like this one!) is available to get some starter libraries from

# New Project Steps
Start a new project using these steps, which walk through creating a blank project and repo, setting up the files, then [optionally] bootstrapping an existing Kicad project into the new project.

### 1. Setup a New Github Repo
This sets up a github repo to start from. Other source-code control systems should be similar - this is not tightly-coupled to github.
* Create a new github repository with a cute name, like `LoadCellAmplifier`. 
  * Get a Readme so you can clone it
  * Get a KICAD .gitignore. You may want to edit this later to not ignore project outputs, data sheets, and other files you may actually want in the project.
  * Put a license in it, too. MIT is a very permissive, free-to-use license good for HW designs.
* Clone the repo to your local disk under a new project directory. Make the new project directory and clone the repo into it. This will make a sub-directory with the name of the Github repo - something like `/LoadCellProject/LoadCellAmplifier`.
* Create these directories under the repo directory /LoadCellProject/LoadCellAmplifier:
  * `/ProjectLibrary` - for Kicad components and footprints
  * `/ProjectOutputs` - for everything you send to fab: gerbers, drill tape...
  * `/ProjectDatasheets` - data sheets & 3rd party docs 
  * `/ProjectOtherFiles` - other stuff like PDF printouts, excel workbooks, etc.
* Edit the default .gitignore. We suggest:
  * Add: `.DS_Store` and `*.zip`
  * Comment out (#) `# *.net` (or delete it)
* It's also possible to start with an existing Kicad project directory. Do the above steps apart from the existing project, then copy the existing project into it to populate the git repo.

### 2. Start a Kicad Project
Open Kicad and create a new Kicad project under the github directory
* From menu /File/New Project/New Project:
  * Navigate to the project directory and change the filename from untitled.pro to something useful. All the project files including the gerbers and drill file will have this name, so something short like `LoadCell` is handy. 
  * When asked, do NOT make a new directory - ignore that warning

### 3. Copy Initial Libraries
This step moves initial component and footprint libraries into place but does not yet register them.
* Copy in the entire ProjectLibrary directory from the source project. This directory should contain the single-underscore libraries such as _active.lib. Don't worry about .bak or .bck files - just get them all.
* If you don't have a source project use this project; it has all the libs but a minimum number of specialized components, and has some you will probably want - like resistors, capacitors, fiducials, test points, etc.
* [Optional] Copy or create global libraries. [See here for explanation and caveats](Library-Management#global-libraries). If you want to use global libs, copy them from a source to your personal global library directory. You will register them later. In this project these libs can be found in the `/GlobalLibrary` directory.
* For a full treatment of this topic see [Starting A New Project With Libs For A Previous Project](Library-Management#starting-a-new-project-with-libs-from-a-previous-project)

### 4. Setup Schematic File and Register Component Libraries
This step does some basic setup of the newly created schematic file. 
* Open _project_.pro, then from there open the schematic (.sch) file
* Right click on the page and use _Grid Select_ to set the grid to 0.050". This will make it align with parts from the component library. Otherwise you are asking for trouble later as parts won't connect to wires.
* Setup pages:
  * From menu: _/File/Page settings_:
    * Set page size to US letter if you don't have an A4 printer
    * Set date, revision, title, company... as required and hit OK to accept. Recommend making Title very descriptive.
* Register local component libraries:
  * From menu: _/Tools/Library Editor_
    * From menu: _/Preferences/Component Libraries_
      * Use `Add` to add _Active.lib, _Passive.lib, & _Connector.lib - in the ProjectLibrary directory
      * These can me multi-selected using SHIFT
      * OPEN these files
      * Check that these have been added at the bottom
      * Once back on the Component Libraries dialog you must hit OK to complete this action
* Register global component libraries [optional]:
  * From menu: _/Tools/Library Editor_
    * From menu: _/Preferences/Component Libraries_
      * Use `Add` to add __Active.lib, __Passive.lib, & __Connector.lib - as global libs 
      * These can me multi-selected using SHIFT
      * OPEN these files
      * Check that these have been added at the bottom
      * Once back on the Component Libraries dialog you must hit OK to complete this action
* Close the Part Library Editor; save and close the schematic file

### 5. Setup PCB File and Register Footprint Libraries
* Open _project_.pro, then from there open the PCB (.kicad_pcb) file
* Right click on the page and use set the grid to something reasonable like 1 mil. 
  * If the screen does not size and move correctly resize the window (who knows why?)
* Setup pages:
  * From menu: _/File/Page settings_:
    * Set page size to US letter if you don't have an A4 printer
    * Set date, revision, title, company... as required and hit OK to accept. Use the same Title as in the schematic.
* Register local footprint libraries
  * From menu: _/Preferences/Footprint Libraries Wizard
    * Select `Files on my computer` and use NEXT to navigate to ProjectLibrary directory which will be under `Users`
    * SHIFT-select all the _xxxxx.pretty directories and hit NEXT
    * Confirm the files (Next)
    * Add files `To the current project only` (Finish)
* Register global footprint libraries [optional]
  * From menu: _/Preferences/Footprint Libraries Wizard
    * Select `Files on my computer` and use NEXT to navigate to ProjectLibrary directory
    * SHIFT-select all the _xxxxx.pretty directories and hit NEXT
    * Confirm the files (Next)
    * Add files `To global library configuration (visible by all projects)` (Finish)
* Save and close the PCB file

## Start or Clone the Project
**Now is a good time to do an Initial Project Setup commit to git and push to origin.**

If you are just starting a new project you can leave now and go to these steps:
* Start a [new schematic](Schematics-(eeschema)#starting-a-new-schematic)
* Start a [new layout](Layout-(pcbnew)#starting-a-new-layout)

Kicad does not have a real way to clone a new project from an existing one, so this is as close as I can get. These steps assume the source schematic is set up using the [Multi-Sheet Schematic](https://github.com/synthetos/LoadCellAdapter/wiki/Schematics-(eeschema)#multi-sheet-schematics) style - with a master sheet containing only hierarchical child pages, and one or more child pages with the actual circuits.

If you want to start from an existing project use these steps:
* Start a [schematic from an existing schematic](Schematics-(eeschema)#importing-schematics-from-a-previous-project)
* Start a [new layout](Layout-(pcbnew)#starting-a-new-layout) using PCBnew

# Footnotes
### Footnote 1: About Global Libraries
Global libraries can be useful if you want to transfer components from one project to another, want to 'register' your local components for use in other projects, or want to to keep a set of common components for use across projects. Components can be exported from a source project to the global lib, then imported from the global lib to the local.

This is not without caveats. If you use a component from a global library in a project, then change that component or foot print later in the global library 

.to your personal Kicad global directory.
Footnote 1

