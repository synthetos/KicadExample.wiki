This page describes starting a new project. Some assumptions:
- Kicad is already installed. Refer to the tutorials if you need help
- A pre-existing Synthetos project (like this one!) is available to get some libraries from
- Uses Github for source code repository

## Setup Github Project
This project was set up starting with an empty github repo then adding in the Kicad files and dirs. It's also possible to start with the Kicad project directory and make a repo from it.  
- Create a new github repository. Get a Readme so you can clone it. Get the Kicad .gitignore
- Clone the repo under a well-named directory. Cloning the repo make a new directory with the name of the Github repo

## Start a Kicad Project w/Initial Schematic and Libraries
- Open Kicad and Create a New Project under the github directory. 
- Name the Untitled.pro file to your project name. When asked, do not make a new directory - ignore that warning.
- Open the schematic (.sch) file
- Place one or more sheets into the master sheet using the Place / Hierarchical Sheet command. Name the sheets and filenames something literal, like Main, or Power, etc. Refer to this [section](Schematics-(eeschema)#multi-sheet-schematics) for guidance. Place a hierarchical sheet even if you think there will only be one sheet in the schematic. You might be wrong, and it makes things easier in any event.
- Copy in libraries form a previous project. Follow instructions [here](Library-Management#starting-a-new-project-with-libs-from-a-previous-project).
