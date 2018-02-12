This page describes starting a new project. Some assumptions:
- Kicad is already installed. Refer to the tutorials if you need help installing
- Github is used for the source code repository
- A pre-existing Synthetos project (like this one!) is available to get some libraries from

## Setup Github Project
This project was set up starting with a new (empty) github repo then adding in the Kicad files and dirs. It's also possible to start with the Kicad project directory and make a repo from it.  
- Create a new github repository. Get a Readme so you can clone it. Also get the Kicad .gitignore, which you may need to edit later to not ignore project outputs and data sheets.
- Clone the repo to your local disk under a Projects or some other well-named directory. Cloning the repo make a new directory with the name of the Github repo - in this example `LoadCellAmplifier`

## Start a Kicad Project & Populate Initial Libraries and Schematic
- Open Kicad and Create a New Project under the github directory. 
- Name the Untitled.pro file to your project name. When asked, do NOT make a new directory - ignore that warning
- Start by [copying component and footprint libraries from a previous project](Library-Management#starting-a-new-project-with-libs-from-a-previous-project)
- Start a [new schematic](Schematics-(eeschema)#starting-a-new-schematic) using the instructions on that page
- Start a [new layout](Layout-(pcbnew)#starting-a-new-layout) using PCBnew
