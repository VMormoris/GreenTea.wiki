# Creating and Setting up a new Project

## Project description

A Green Tea Project is basically a folder where the Engine stores all the files that are needed to remember what were you working on. The Engine stores a lot of files in order achieve a better user experience when you close and reopen it at a later time. But right now we will focus only on the files that are mandatory for creating a new project.

Every Green Tea Project is consisted of at least four parts:
* Your game **Assets**.
* Your game Logic (**Scripts**). (Only C++ is supported currently).
* A ```premake5.lua``` file.
* A ```.gt``` file

**Note:** _Currently the Engine uses absolutes paths in order to reference the assets you are using. So moving your project on another path won't work out of the box. A future version of the Engine will address this issue._

## Creating a new Project

To create a new project we first need to create the folder that will hold all it's files. The location of the folder can be anywhere you like. But we recomend that you name it as your project.

**Assets:**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After you have created the folder that will store your project. It's time to create a place where all your Assets should be stored. Just create a folder named: ```Assets``` inside your project folder.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**(Optional):** _It's good practice to **NOT** store all your assets on the same directory so we recomend that you create at least two subdirectories: ```Assets/Scenes``` and ```Assets/Textures```._

**Scripts:**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Next we have to create the folder that will contain our Game Logic. This folder must be named as your project. Additionally you have to create a subfolder named: ```src``` and two files named: ```exports.h``` and ```exports.cpp```.

**premake5.lua**:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Last but not least we have to create the premake file. Create a file named ```premake5.lua``` base on the template that can be found [here](https://github.com/VMormoris/GreenTea/blob/master/Sandbox/premake5.lua). Don't forget:
* To change the variables inside your ```premake5.lua``` file:
    * ```ProjectName = <your project's name>```
    * ```GreenTeaDir = <path to your local copy of Engine>```
* Run premake to generate a visual studio solution:
    * ```premake5 vs20**``` _(where "**" your version of Visual Studio)_

<br>

_An example of the desired folder structure for project named **Sandbox**:_
```
Sandbox:
- Sandbox/Assets:
    - Sandbox/Assets/Scenes
    - Sandbox/Assets/Textures
- Sandbox/Sandbox:
    - Sandbox/Sandbox/src
    - Sandbox/Sandbox/exports.h
    - Sandbox/Sandbox/exports.cpp
- premake5.lua
```

## Extra step

Because the Engine is currently transitioning into a state where creating a project will be done automatically. Before your are ready to start your project you will need on more step (will be moved to premake next version). Just create an extra file inside your project folder named as your project with ```.gt``` as extension. The file must contain a single line:<br>
```<your project's name>.dll```


## Starting your project

If this is your first time using the Engine:
* Right Click on the ```.gt``` file you created 
* Select the __Open With__ option
* Make sure you have checked: ```Always use this app to open .gt files```
* Select the CupOfTea.exe as the application
    - Located in: ```<path to your local copy of the Eninge>/bin/Release-windows-x86_64/CupOfTea``` 

From now on to start any of your project just double click on your ```.gt``` file.

