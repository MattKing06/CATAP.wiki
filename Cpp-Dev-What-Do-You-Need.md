### Tools
To setup your local version of CATAP you will need to build our third-party libraries, and install the following tools:
  - CMake 3.13.2 ([download installer (.msi) here](https://github.com/Kitware/CMake/releases/tag/v3.13.2))
  - Python 3.6.7, comes with the option of Debug version and PythonLibs ([download installer here](https://www.python.org/downloads/release/python-367/))
  - Visual Studio Community 2013 ([download installer here](https://my.visualstudio.com/Downloads?q=visual%20studio%202013&wt.mc_id=o~msft~vscom~older-downloads))
  - Git ([download installer here](https://git-scm.com/download/win))
### Third-party Libraries
You can find the sources and build tools for our third-party libraries below:

  - Boost Libraries ([download .zip file here](https://www.boost.org/users/history/version_1_63_0.html))
  - EPICS Base 3.14.12.5 ([download .zip file here](https://epics.anl.gov/download/base/baseR3.14.12.5.tar.gz))
  - YAML C++ Library ([git clone here](https://github.com/jbeder/yaml-cpp)) 
  - Visual Studio Libraries [Windows users] (comes packaged with Visual Studio Community)
  - GCC [Linux users]

After you have downloaded the source files and build tools, follow the instructions below to compile the third-party libraries.

***

#### CMake

For Windows users, once you have downloaded the installer, complete the installation wizard, and you should be ready to use CMake.

For Linux users, you can install CMake by using your chosen package manager: `apt-get` or `yum` depending on your flavour of linux. 

The version of CMake used by CATAP is 3.13.2 but most sub-versions of CMake 3 will work, so your installation command will be of the form:
`sudo apt-get install cmake` (on Ubuntu this will install CMake 3.10.2)

If you wish to upgrade the default installation on Linux, instructions can be found [here](https://www.claudiokuenzler.com/blog/796/install-upgrade-cmake-3.12.1-ubuntu-14.04-trusty-alternatives)


***

#### Python 

For Windows users, you can download the Python 3 installer [here](https://www.python.org/downloads/release/python-367/). Make sure you download the appropriate installer for your architechture (x64/x32-bit).

You should install Python in your C: drive (`C:\Python36`), and then make sure you add that path to your `PATH` System Environment Variable so that CMake can find it.

For Linux users, to get Python 3.6.7, you will have to build from source
##### Download, configure, and build
Follow the commands below to download, configure, and build Python 3.6.7 (this will take a while...)
```
wget --no-check-certificate https://www.python.org/ftp/python/3.6.7/Python-3.6.7.tgz
tar -xzvf Python-3.6.7.tgz
cd Python-3.6.7/
sudo ./configure --prefix=/usr/local/python3.6 --enable-optimizations --with-pydebug
sudo make -j4 && make install
```
##### Running Python

You still might not be able to run Python 3 directly from command line because your `/usr/local/` path may not be in your system-path. To solve this, we add a couple of soft-links by running the commands below:
```
ln -s /usr/local/python3.6.7/bin/python3.6 /usr/bin/python3
ln -s /usr/local/python3.6.7/bin/python3.6 /usr/bin/python3.6
```
Now you can run Python 3.6.7 from command line:

`python3`
 



***

#### Visual Studio Community & Libraries

Once you have downloaded the Visual Studio Community 2013 (with update 5) installer, complete the wizard. The MSVC compiler, linker, and associated libraries should be packaged within the installation, so once the install is complete, you should be ready to move onto the next steps. 

Make sure that you add the directory containing the compiler `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\` to your `PATH` environment variable.

***

#### GCC

The MSVC compiler, linker, and libraries are not recommended for use of Linux systems. So CATAP builds support GCC for linux users as well!

Most likely, GCC will already be installed on your system so see if you can run it by typing:
`gcc` into your command line.

If you do not have it installed, using your chosen package manager, you can install GCC with the following commands:

```
sudo apt update
sudo apt install build-essential
sudo apt-get install manpages-dev
gcc --version
```

***

#### Git

If Git is not already installed on your machine, you can install it in the follows ways:

Windows users can download the installer [here](https://git-scm.com/download/win), follow the wizard through and your installation should be done!

Linux users can install git using their chosen package manager, instructions to do that can be found on the git webpage [here](https://git-scm.com/download/linux).


***

#### Boost Libraries

Installing the Boost libraries happens in two parts, configuring the build, and then finally the build itself. You can find the library source code for Boost 1.63.0 [here](https://www.boost.org/users/history/version_1_63_0.html). You should download this source directory to `C:\boost\`.

##### Configuring the build
To configure Boost we must use the Bootstrap tool that comes with Boost. Open a command line in the directory of the boost source code you have just downloaded and type the following commands:
- To ensure the correct environment variables have been set for the MSVC compiler:
```
# change directory to Visual Studio installation directory
cd C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC
# if you only want 32-bit boost libraries, change directory, and run the batch script 
cd bin
vcvars32.bat
# if you only want 64-bit boost libraries, change directory, and run the batch script
cd bin\x86_amd64
vcvarsx86_amd64.bat
```

now to configure Boost, using the same command line window:
```
# change directory back to the boost download folder
cd C:\boost\
```

- Open the file `project-config.jam` and add/change the Python section to this:
```
# ---------------------
# Python configuration.
# ---------------------

# Configure specific Python version.
using python : 3.6 : C:\\Python36\\python.exe 
	: C:\\Python36\\include
	: C:\\Python36\\libs
	: <python-debugging>off ;
 
```
- This will tell boost where to find Python 3.6 when it needs to build the Boost.Python libraries.

- Now we are ready to run the Bootstrap script:

```
bootstrap.bat --with-python3
```
##### Building Boost

To build boost for Windows, run the following command:
 - for x64 bit libraries
```
b2 -j4 toolset=msvc-12.0 address-model=64 architecture=x86 --build-type=complete stage --stagedir=stage
b2 -j4 toolset=msvc-12.0 address-model=64 architecture=x86 --with-python --build-type=complete stage --stagedir=stage
```
 - for x32 bit libraries
```
b2 -j4 toolset=msvc-12.0 address-model=32 architecture=x86 --build-type=complete stage --stagedir=stage/x32
b2 -j4 toolset=msvc-12.0 address-model=32 architecture=x86 --with-python --build-type=complete stage --stagedir=stage/x32 
```

Again, this will take a while...

If you have any issues with the Boost.Python libraries building, check that your Python version (x32/x64 bit) is the same as the boost version you are trying to build!

***

#### EPICS Base 3.14.12.5

For Windows users, we will need to install a few tools to run the scripts for building EPICS base. Follow the instructions [here](https://epics.anl.gov/base/win32.php) to download the Strawberry Perl compiler (which comes with gcc and GNU-make which are also needed by EPICS base). Download the [EPICS base 3.14.12.5](https://epics.anl.gov/download/base/baseR3.14.12.5.tar.gz) source. 

Find the tar.gz file and extract it using WinZip/7zip. this will produce a .tar file, which we will extract again to `C:\epics\`. The source should now be located in `C:\epics\base-3.14.12.5`

After installing Perl, and additional tools, run the following commands in a command line window:
```
# FOR x64 bit LIBRARIES
set EPICS_HOST_ARCH=windows-x64
# FOR x32 bit LIBRARIES
set EPICS_HOST_ARCH=win32-x86
set PATH=C:\GNUMake\bin;C:\Strawberry\perl\bin;%PATH%
# FOR x64 bit LIBRARIES
"C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat" x86_amd64
# FOR x32 bit LIBRARIES
"C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat" x86
```
This will ensure that the correct environment variables (MSVC compiler version) has been set. Now you will be ready to build EPICS base:
```
cd C:\<directory-for-epics-source>
make clean uninstall
make install
```
When building the x64-bit version of EPICS base, you will most likely run into some problems. One of the problems that appeared during our builds was with the SoftIOC Makefile.

To fix the Makefile problem, simply copy and paste [this version](https://epics.anl.gov/viewvc/EPICS%20Repository/base/src/softIoc/Makefile?view=markup) into the source version of `src/softIOC/Makefile`

Once saved, try and run `make install` again.

Once successfully built, you can check that the correct libraries have been constructed by looking for `Com.lib` and `ca.lib` in the directory `<epics-dir>\lib\windows-x64`(change last folder based on the version of EPICS base you have built). Add `C:\epics\base-3.14.12.5\bin\<version>` and `C:\epics\base-3.14.12.5\lib\<version` to your system PATH environment variable.

If you are struggling to build the EPICS base successfully, please talk to one of the CATAP developers for assistance.
Or search the [EPICS Tech-Talks Email list](https://epics.anl.gov/tech-talk/) for your error to see if they have a fix for it.

***

#### YAML C++ Library
Installing the YAML C++ library is a good practice for using CMake to create a Visual Studio project, and then using Visual Studio to build a library.

Start by cloning the source code for the YAML C++ library using git:
```
git clone https://github.com/jbeder/yaml-cpp.git C:\yaml
```
Create a build directory in your C: drive, this is where the library will be built to:
```
mkdir C:\yaml-cpp-build
```
Now, open CMake, click the `Browse Source...` button and find `C:\yaml`

Click the `Browse Build...` button and find `C:\yaml-cpp-build`

Press Configure (choose generator Visual Studio 12 2013 Win64 or Visual Studio 12 2013) and click `Finish` , wait, and then press Generate once configuration has completed.

You can now open the yaml-cpp project in Visual Studio by clicking the `Open Project` button in the CMake GUI.

You will be greeted with a selection of things to build in the window on the right-hand side:

[[images/yaml-cpp-visual-studio-layout.PNG]]

You can see the configuration you are building (`Debug/Release`) in the top of the Visual Studio GUI. We will need to build the yaml-cpp libraries for both Debug and Release so it doesn't matter which one is chosen by default.

[[images/yaml-cpp-config-select.PNG]]

Right-click on the `INSTALL` target, and click build.

[[images/yaml-cpp-build-install-target.PNG]]

Change the configuration to Debug or Release, whichever one was not chosen when you opened Visual Studio.

[[images/yaml-cpp-config-select.PNG]]

Right-click on the `INSTALL` target, and click build.


[[images/yaml-cpp-build-install-target.PNG]]

You will receive warnings about building google-test, this doesn't matter, as long as our libraries have been built.

Check the libraries have been built by opening the `C:\yaml-cpp-build` directory, going to the Debug folder and making sure that: `yaml-cpp.lib`,`libyaml-cppmdd.lib` are present.

[[images/yaml-cpp-debug-libraries.PNG]]

Now go to the Release folder, and make sure that `libyaml-cppmd.lib` is present.

[[images/yaml-cpp-release-libraries.PNG]]



***
