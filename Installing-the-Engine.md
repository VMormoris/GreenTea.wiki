# Installing the Engine

Currently the Engine is running only on Windows. And installing as well as creating projects it's a manual procedure.

## Clonning the Engine

The first thing you need in order to install the Engine is to clone the desired version
* __For 2D:__ ```git clone --recursive https://github.com/VMormoris/GreenTea```.
* __For 3D:__ ```git clone --recursive https://github.com/VMormoris/GreenTea/tree/3D```.

## Setting up premake (Optional)

Green Tea engine comes with [premake5](https://github.com/premake/premake-core) for managing it's projects (Premake can be found under: 3rdParty/premake/Windows). Because of this is recommended to setup premake in Enviroment path. In order to achieve this:

* _Right Click: **This Computer** and Select: **Properties**._
* _Click: **Settings for advanced users**._
* _Click: on the button **Enviroment Variables**._
* _Add to variable: **Path** the path to your local copy of premake5.exe ._

If you need more information about how to use premake I will suggest you looking at their [wiki page](https://github.com/premake/premake-core/wiki).

## Building Green Tea

In order to build the Engine you need to run premake from the folder where you saved the Engine during the _Clonning_ step:

* _Open the command line and navigate to the appropriate directory._
* _Run:_ ```premake5.exe vs20**``` _or_ ```3rdParty\premake\Windows\premake5.exe vs20**``` _depending on if you have setup premake or not._
  - Change the "**" to the version of Visual Studio you are running.

After premake is finishes a GreenTea.sln file has been produced you can double click on it to build and try out the Engine. It is important to keep in mind that logic for your games is being loaded at runtime. Because of this if you want write Scripts you need to Run the Engine as a stand alone application (**NOT** through Visual Studio) and in Release mode.