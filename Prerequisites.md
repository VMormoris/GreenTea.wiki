# Prerequisites

# Platform

Currently the Green Tea engine can be run only on Windows Platforms (and it has been tested only Windows 10). Additionally games that made with this is Engine also target Windows as their Platform.

# Premake5

Green Tea and it's projects are using [premake5](https://premake.github.io/) in order to generate the necessary project files. Thus you will need to have downloaded and be able to run `premake` from the command line before you start building and using the Engine. You can download a prebuild binary either from their [webpage](https://premake.github.io/download) or the [github page](https://premake.github.io/download).
<br><br>
After you have downloaded the latest prebuild binary you need to setup the appropriate enviroment in order to able to run the premake from the command line:
<br>

* _Open **File Explorer**._
* _Right Click: **This PC** and Select: **Properties**._
* _Click: **Advanced system settings**._
* _Click: on the button **Enviroment Variables**._
* _Add to variable: **Path** the path to your local copy of premake5.exe ._
    - _If the variable __Path__ doesn't exist create it by pressing the __New...__ button._

<br>

_If you need more information about how to use premake I will suggest you looking at their [documentation](https://premake.github.io/docs/)._

# C++17 compiler

You will neeed a modern C++ compiler with support for `C++17` as well as Windowns API calls. The recomended version of Visual Studio (see bellow) should be covering you.

# git (recommended - optional)

In order be able to run the Engine you must first download and build the source code yourself. Because of this it's recommended to install `git`. Since it will make the procces of dowloading the current as well as the future versions much easier. You can dowload the installer from their [webpage](https://git-scm.com/downloads).
<br>
<br>
_If you want to learn more about how git works they are a lot of great resources online, as well a very in depth [documentation](https://git-scm.com/doc) on their [website](https://git-scm.com/) that contains:_
* _[References](https://git-scm.com/docs)_
* _[e-book](https://git-scm.com/book/en/v2)_
* _[Videos](https://git-scm.com/videos)_
* _[other resources](https://git-scm.com/doc/ext)_

# Visual Studio 2019 (recommended - optional)

I reccomend to use Visual Studio 2019 or later, but any version that supports `C++17` will be capable of building the Engine as well used for coding your own Scripts*. You can download the latest version of Visual Studio from their [website](https://visualstudio.microsoft.com/).

\* Although any version of Visual Studio that supports `C++17` will be capable of writing your scripts. The engine assumes you are running Visual Studio 2019 or later and builds the project files accordingly. If you are using an earlier version and you are running into problems when trying to open the scripts solution, jump into the command line navigate to the directory that contains your folder and enter `premake5 vs20**`.

# Other editors

If you don't want to use Visual Studio as your IDE then you have to be able to run `msbuild` from the command line. In order to build the Engine and your scripts manually.