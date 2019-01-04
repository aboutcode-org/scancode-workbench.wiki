# Building
 
* [Linux](https://github.com/nexB/scancode-workbench/wiki/Building#linux)
* [macOS](https://github.com/nexB/scancode-workbench/wiki/Building#macos)
* [Windows](https://github.com/nexB/scancode-workbench/wiki/Building#windows)
 
## Requirements
 
### Linux
* Python 2.7
* [Node.js](https://nodejs.org/en/) 6.x or later
* npm 3.10.x or later but <= 5.2.0 (run `npm install npm@5.2.0 -g`)
 
### MacOS
* Python 2.7
* [Node.js](https://nodejs.org/en/) >=6.x or later but <=8.9.4
* npm 3.10.x or later but <= 5.2.0 (run `npm install npm@5.2.0 -g`)
* Command Line Tools for [Xcode](https://developer.apple.com/xcode/downloads/) 
(run `xcode-select --install` to install)
 
### Windows
* [Node.js](https://nodejs.org/en/) 6.x or later
* npm 3.10.x or later but <= 5.2.0 (run `npm install npm@5.2.0 -g`)
* Python v2.7.x
  * Make sure your Python path is set. To verify, open a command prompt and 
  type `python`. Then, the version of python will be displayed.
* Visual C++ Build Environment:
  * Either:
    * Option 1: Install [Visual C++ Build Tools 2015](http://landinghub.visualstudio.com/visual-cpp-build-tools) (or modify an existing installation) and select *Common Tools for Visual C++* during setup. This also works with the free Community and Express for Desktop editions. 
    * Option 2: Install [Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs) (Community Edition or better)
  * Note: Windows 7 requires [.NET Framework 4.5.1](http://www.microsoft.com/en-us/download/details.aspx?id=40773)
  * Launch cmd, `npm config set msvs_version 2015`
