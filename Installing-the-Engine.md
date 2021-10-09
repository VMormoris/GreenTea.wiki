# Installing the Engine

## Clonning the Engine

The first thing you need in order to install the Engine is to clone the repository:
* __For 2D:__ ```git clone --recursive https://github.com/VMormoris/GreenTea```.

## Building Green Tea Engine

In order to build the Engine you need to run premake from the folder where you saved the Engine during the _Clonning_ step:

* _Open the command line and navigate to the appropriate directory._
* _Run:_ ```premake5.exe vs20**```._
  - Change the "**" to the version of Visual Studio you are running [more info](https://premake.github.io/docs/Using-Premake).

After premake is finishes a GreenTea.sln file has been produced you can double click on it to build and try out the Engine. It is important to keep in mind that logic for your games is being loaded at runtime. Because of this if you want write Scripts you need to Run the Engine as a stand alone application (**NOT** through Visual Studio) and in Release mode.