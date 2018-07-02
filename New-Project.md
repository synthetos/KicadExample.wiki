This page describes starting a new project. Some assumptions:
* Kicad is already installed. Refer to the tutorials if you need help installing
* Github is used for the source code repository, with a local copy of git
* A pre-existing Kicad project (like this one!) is available to get some libraries from

# New Project Steps
Start a new project using these steps, which walk through creating a blank project and repo, setting up the files, then [optionally] bootstrapping an existing Kicad project into the new project.

### 1. Setup a New Github Repo
This sets up a github repo to start from. Other source-code control systems should be similar - this is not tightly-coupled to github.
* Create a new github repository with a cute name, like `LoadCellAmplifier`. 
  * Get a Readme so you can clone it
  * Get a KICAD .gitignore. You may want to edit this later to not ignore project outputs, data sheets, and other files you may actually want in the project.
  * Put a license in it, too. 
* Clone the repo to your local disk under a new project directory. Make the new project directory and clone the repo into it. This will make a sub-directory with the name of the Github repo - something like `/LoadCellProject/LoadCellAmplifier`.
* Create these directories under the repo directory /LoadCellProject/LoadCellAmplifier:
  * `/ProjectLibrary` - for Kicad components and footprints
  * `/ProjectOutputs` - for everything you send to fab: gerbers, drill tape...
  * `/ProjectDatasheets` - data sheets & 3rd party docs 
  * `/ProjectOtherFiles` - other stuff like PDF printouts, excel workbooks, etc.
* Edit the default .gitignore. We suggest:
  * Add:
    * *.DS_Store
    * ProjectOutputs.zip
  * Delete:
    * *.net
* It's also possible to start with an existing Kicad project directory. Do the above steps apart from the existing project, then copy the existing project into it to populate the git repo.

### 2. Start a Kicad Project
Open Kicad and create a new Kicad project under the github directory
* From menu /File/New Project/New Project:
  * Navigate to the project directory and change the filename from untitled.pro to your project name
  * When asked, do NOT make a new directory - ignore that warning

### 3. Copy Initial Libraries
This step moves initial component and footprint libraries into place but does not yet register them.
* Copy in the entire ProjectLibrary directory from the source project. Don't worry about .bak or .bck files
* If you don't have a source project use this one; it has all the libs but a minimum number of specialized components, and has some you will probably want - like resistors, capacitors, fiducials, test points, etc.
* For a full treatment of this topic see [Starting A New Project With Libs For A Previous Project](Library-Management#starting-a-new-project-with-libs-from-a-previous-project)

### 4. Setup Schematic File and Register Component Libraries
This step does some basic setup of the newly created schematic file. 
* Open _project_.pro, then from there open the schematic (.sch) file
* Right click on the page and use _Grid Select_ to set the grid to 0.050". This will make it align with parts from the component library. Otherwise you are asking for trouble later as parts won't connect to wires.
* From menu: _/File/Page settings_:
  * Set page size to US letter if you don't have an A4 printer
  * Set date, revision, title, company... as required and hit OK to accept
* Register Component Libraries
  * From menu: _/Tools/Library Editor_
    * From menu: _/Preferences/Component Libraries_
      * Use Add to add _Active.lib, _Passive.lib, & _Connector.lib - in the ProjectLibrary directory
      * These can me multi-selected using SHIFT
      * OPEN these files
      * Once back on the Component Libraries dialog you must hit OK to complete this action
      * Re-open Component Libraries to confirm that these have been added to the bottom of the list
* Close the Part Library Editor; save and close the schematic file

### 5. Setup PCB File and Register Footprint Libraries
* Open _project_.pro, then from there open the PCB (.kicad_pcb) file
* Right click on the page and use set the grid to something reasonable like 1 mil
* From menu: _/File/Page settings_:
  * Set page size to US letter if you don't have an A4 printer
  * Set date, revision, title, company... as required and hit OK to accept
* Register Component Libraries
  * From menu: _/Preferences/Footprint Libraries Wizard
    * Select `Files on my computer` and use NEXT to navigate to ProjectLibrary directory
    * SHIFT-select all the _xxxxx.pretty directories and hit NEXT
    * Confirm the files (Next)
    * Add files `To the current project only` (Finish)
* Save and close the PCB file

Now is a good time to commit to git and push to origin.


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

* Open the schematic file and do these [initialization steps]()
* Start a [new schematic](Schematics-(eeschema)#starting-a-new-schematic) using the instructions on that page
* Start a [new layout](Layout-(pcbnew)#starting-a-new-layout) using PCBnew
* You may want to commit at this point and push the repo back to origin
* You are done with these instructions
* Skip this step if you are cloning an existing project - move on the next step instead.

### Cloning A Project
Kicad does not have a real way to clone a new project from an existing one, so this is as close as I can get. These steps assume the source schematic has a master page containing only hierarchical child pages, and one or more child pages with the actual circuits.

Perform these steps adfter you have [created the Kicad project](#Start-a-Kicad-Project) and [copied and registered the component and footprint libraries](Library-Management#starting-a-new-project-with-libs-from-a-previous-project).



* Place one or more sheets into the master sheet using the Place / Hierarchical Sheet command and drawing a box for each sheet. Name the sheets and filenames something literal and functional, like Main, or Power, Motor1, etc. 
  * Place a hierarchical sheet even if you think there will only be one sheet in the schematic. You might be wrong, and it makes things easier in any event.
* See this if you want to [start a new project using parts of an old schematic](#importing-schematics-from-a-previous-project)