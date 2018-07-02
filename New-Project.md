This page describes starting a new project. Some assumptions:
* Kicad is already installed. Refer to the tutorials if you need help installing
* Github is used for the source code repository
* A pre-existing Kicad project (like this one!) is available to get some libraries from

# New Project Steps
Start a new project using these steps, which walk through creating a blank project and repo, then continue by showing how to bootstrap an existing Kicad project into a new project (which is mostly what I do).

### Setup a New Github Repo
This sets up a github repo to start from. Other source-code control systems should be similar - this is not tightly-coupled to github.
* Create a new github repository with a cute name, like `LoadCellAmplifier`. 
  * Get a Readme so you can clone it
  * Get a KICAD .gitignore
  * Put a license in it, too
* Clone the repo to your local disk under a new project directory. Make the new project directory and clone the repo into it. This will make a sub-directory with the name of the Github repo - something like `/LoadCellProject/LoadCellAmplifier`.
* Create the Following directories under the repo directory /LoadCellProject/LoadCellAmplifier:
  * `/ProjectLibrary` - for Kicad components and footprints
  * `/ProjectOutputs` - for everything you send to fab: gerbers, drill tape...
  * `/ProjectDatasheets` - data sheets & 3rd party docs 
  * `/ProjectOtherFiles` - other stuff like PDF printouts, excel workbooks, etc.
* You may also want to make or import a Kicad .gitignore. If you [download one](https://github.com/github/gitignore/blob/master/KiCad.gitignore) you may need to edit later to not ignore project outputs, data sheets, and other files you may actually want in the project.
* It's also possible to start with an existing Kicad project directory. Do the above steps, then copy the existing project into it to populate the git repo. 

### Start a Kicad Project
- Open Kicad and create a new Kicad project under the github directory:
- Name the Untitled.pro file to your project name. When asked, do NOT make a new directory - ignore that warning

### Populate Initial Libraries and Schematic
- Start by [copying component and footprint libraries from a previous project](Library-Management#starting-a-new-project-with-libs-from-a-previous-project)
- Start a [new schematic](Schematics-(eeschema)#starting-a-new-schematic) using the instructions on that page
- Start a [new layout](Layout-(pcbnew)#starting-a-new-layout) using PCBnew

### Cloning A Project
Kicad does not have an easy way to clone a new project from an existing one. This is as close as I can get.

* and follow the two steps on this page
* Create a new empty repo in github named what
* [Setup Github Project](https://github.com/synthetos/LoadCellAdapter/wiki/New-Project#setup-github-project) (see above) by cloning the repo into a your new project directory  