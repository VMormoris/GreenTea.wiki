# Green Tea Projects

Every Green Tea Project is consisted of four parts:
* _Your game **Assets**._
* _Your game Logic (**Scripts**)._ (Only C++ is supported currently).
* _A ```.gt``` or ```.gt3d``` file for the 2D and the 3D verions respectively._  
* _A ```premake5.lua``` file._

Creating a new Green Tea project is a very similar procedure of setting up an already created project on another Computer. Thus I will describe what is need to be done in order to setup the **Sandbox** (the example project that comes together with the Engine).

## Setting up Sandbox

As you can see the **Sandbox** already comes with it's four parts as specified above.<br><br>

**Let's start by modyfing the premake file:**<br>
* _Open the_ ```premake5.lua``` _file with the editor of your choosing._
* _Change the variable:_ ```ProjectName``` _to the desired name for your project. (Leave it as it is if you setting up Sandbox)_
* _Change the vaiable:_ ```GreenTeaDir``` _to the path where your Local copy of Green Tea is located._
* _Open cmd and run_ ```premake5.exe``` _to generate a Visual Studio project for **Sandbox** as described in the Installation step._

**The** ```.gt``` **files are contain information for the Engine**<br>
_Currently the only things that are being stored in this file are the .dll that must be loaded and the Scene that the user was working on previously. If you creating a new project you need to create file as such and write the name of the .dll that will be loaded (Use "ProjectName".dll)._
<br><br>
_If this is your first time using the Engine, regardless if you creating a new project or setting up **Sandbox**, I will recommend you  to Right Click the .gt file and Select Open With CupOfTea.exe (That was build during the Installation step from Visual Studio **-Use the Release mode-**)._

**When moving a project (Including setting up Sandbox):**<br>
_We need to change the paths for Assets on our Scene's files and Code._