The suggested development environment for CATAP development is Visual Studio Community 201X, an open-source Integrated Development Environment created by Microsoft. The following instructions will show you how to create a Visual Studio project for CATAP using CMake.

### Getting Started
Hopefully you have installed and compiled the tools and libraries for CATAP development, if not, you can see how to do that [here](./Cpp-Dev:-Tools,-Libraries,-and-Configurations).

#### Cloning

To build the project, you can clone the source repository from our [Github](https://github.com/MattKing06/CATAP). To clone, type in the following command using Git Bash:
```
git clone https://github.com/MattKing06/CATAP.git CATAP
```
[[images/git-clone-snap.PNG]]

This will clone the repository onto your local PC into a folder called CATAP.
[[images/git-clone-complete-snap.PNG]]

#### Configuring with CMake
We will now set up an "out-of-source" build of CATAP, this keeps our source and build separate so we don't affect the source code by building it (adding .exes by mistake etc.). Follow the instructions below to set up your CATAP Visual Studio project:

- Create an empty build directory called something like CATAP-build
- Open CMake-gui

[[images/cmake-gui-search.png]]

- Set Source: CATAP
- Set Build: CATAP-build

[[images/cmake-source-and-build-set.PNG]]
- Press Configure
- Select Visual Studio 2012 64bit or Visual Studio 2012 generator depending on your build

[[images/cmake-choosing-generator.png]]

- Press Generate
- Press Open Solution

### Project Layout

[[images/visual-studio-project-layout.PNG]]

### Building CATAP Tests

### Building CATAP for Python 3

### Running the Example Python Script


### Building CATAP Debug x64
