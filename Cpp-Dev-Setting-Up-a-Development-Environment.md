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

The first time you open CATAP in Visual Studio, you will see the project layout on the right-hand side on the window. Each item in the list is called a package, and we can build them separately, or all together.

[[images/visual-studio-project-layout.PNG]]

##### Packages

One thing to note is the two different types of packages we have. Since every source file we have should be tested, we create a separate package for each test; these are built as .exe files which allow us to run our tests from command line.

The packages that do not end in test, are tied directly with the CATAP directory structure; building one of these packages will compile the source code within that directory.

For example, building the Hardware package will compile `Hardware.cpp`, `Magnet.cpp`,..etc. as well as the packages that they depend on (EPICSInterface, ConfigReader, LoggingSystem).


### Building CATAP Tests

Building and running the CATAP tests is a good way to check you have installed the right libraries and setup the project correctly so that Visual Studio can access them.

To build a test package, right-click on one, and select `Build..` 

[[images/catap-visual-studio-build-test.png]]

##### Potential Errors

If you get an error saying `error LNK1104: cannot open file 'python36.lib'`:

[[images/catap-visual-studio-python-36-lib-missing.PNG]]

CMake has tried to give Visual Studio the debug python library `python36_d.lib`. 

To fix this:
- right-click on the package
- select "Properties"
1. Go to "Linker"
2. Go to "Input"
3. Click the drop-down menu on "Additional Dependencies" 
4. choose `<Edit...>`

[[images/catap-visual-studio-fix-python-lib-missing.png]]

- Find `C:\Python36\libs\python36_d.lib` and change to `C:\Python36\libs\python36.lib`
- Try and build the test package again.

When built successfully, you will have an output that looks like this:
 [[images/catap-visual-studio-successful-build.PNG]]

You may see warnings during the build that say `conversion from XXX to YYY, possible loss of data`. This warning is to do with building a x64-bit flavour of CATAP and should be ignored.

Ultimately, if you get the successful build message at the end of your build ouput, you should have an executable test.

### Running CATAP test

Now you've built your test, running it is the best way to see if everything has worked as expected.

To do this, open up a command line and navigate to the build directory (`CATAP-build`) and type the following commands:
```
cd testBin
# If you have built in Debug
cd Debug
# If you have built in Release
cd Release
# For example, if you have built the HardwareTest package
HardwareTest.exe
```
After running, you should get the message:

[[images/catap-run-hardware-test-success.PNG]]


### Building CATAP for Python 3

To create a Python library (.pyd) of CATAP, simply right-click the PythonInterface package in Visual Studio and select build.

You may get the `error LNK1104: cannot open file 'python36.lib'` message again, just solve it as you did before and try to rebuild the package.

Once you get the successful build message, you can find the `CATAP.pyd` file in the `CATAP-build\PythonInterface\<Debug/Release>\` directory.

You may also need to copy and paste the Boost Library `.dll` files (found in `boost\stage\lib\`) to the PythonInterface Debug/Release directory to run the example python script below. Alternatively, you can add the path to the Boost Library .dll files to your System PATH environment variable.

### Running the Example Python Script

The example script at the bottom of this section will demonstrate how to control basic aspects of the CATAP library.

We start by setting up a HardwareFactory, setting it up, getting a MagnetFactory from it, and then setting/getting parameters using class variables, methods, and the Factory itself.

To run the example script, follow these instructions:
- Copy and paste the script below into a `.py` file (`catap_test_script.py`) in the `CATAP\<Debug/Release>` directory where `CATAP.pyd` is located.
- run the command `python catap_test_script.py` to exectue the script.

```Python
from CATAP import HardwareFactory
from CATAP import STATE
import os
# SETTING EPICS ENVIRONMENT VARIABLES TO ACCESS VIRTUAL ACCELERATOR #
os.environ["EPICS_CA_AUTO_ADDR_LIST"] = "NO"
os.environ["EPICS_CA_ADDR_LIST"] = "192.168.83.246"
os.environ["EPICS_CA_MAX_ARRAY_BYTES"] = "10000000"
os.environ["EPICS_CA_SERVER_PORT"] = "6000"

# Define VIRTUAL_EPICS True so we talk to Virtual Accelerator
VIRTUAL_EPICS = True
# Define Magnet PV names
HCOR_PV = "VM-CLA-C2V-MAG-HCOR-01"
VCOR_PV = "VM-CLA-C2V-MAG-VCOR-01"
# Create HardwareFactory
HF = HardwareFactory(VIRTUAL_EPICS)
# Setup HardwareFactory
HF.setup("Magnets", "nominal")
# Fetch MagnetFactory from HardwareFactory
MF = HF.getMagnetFactory()
# Set Debug-messages On
MF.logger.debugMessagesOn()

# tying up some magnet objects from magnet factory
test_hcor_mag = MF.getMagnet(HCOR_PV)
test_vcor_mag = MF.getMagnet(VCOR_PV)

# turning both magnets ON using magnet class variable
test_hcor_mag.psu_state = STATE.ON
test_vcor_mag.psu_state = STATE.ON

# accessing the current from Magnet Factory
MF.setCurrent(HCOR_PV, 10.0)
MF.setCurrent(VCOR_PV, 10.0)
input()
print('current via name (HCOR):', MF.getCurrent(HCOR_PV))
print('current via name (VCOR):', MF.getCurrent(VCOR_PV))

# accessing the current from Magnet class method
print('current via mag object method (HCOR):', test_hcor_mag.getCurrent())
print('current via mag object method (VCOR):', test_vcor_mag.getCurrent())

# accessing the current from the Magnet class variable
print('RIcurrent via mag object variable (HCOR): ', test_hcor_mag.ri_current)
print('RIcurrent via mag object variable (VCOR): ', test_vcor_mag.ri_current)

# setting magnet current from magnet class variable:
test_hcor_mag.current = 1
print('current via mag object method (HCOR):', test_hcor_mag.current)

# setting magnet current from Magnet Factory method:
currents = MF.getCurrents([HCOR_PV, VCOR_PV])
print('currents from name list: ', currents)

# creating a dictionary of Magnet PVs and Currents to be set
mag_and_current_dict = {"VM-CLA-C2V-MAG-HCOR-01":3.0, "VM-CLA-C2V-MAG-VCOR-01":3.0}

# set currents using dictionary
MF.setCurrents(mag_and_current_dict)

# get current as a dictionary
current_after = MF.getCurrents([HCOR_PV, VCOR_PV])
print ('currents from name list after set: ', current_after)

# get RI currents as a dictionary
ri_current_after = MF.getRICurrents([HCOR_PV, VCOR_PV])
print ('RI currents from name list after set: ', ri_current_after)

# setting magnet current from magnet class method
test_hcor_mag.setCurrent(1)
print('current via mag object method (HCOR):', test_hcor_mag.getCurrent())

# getting magnet PSU state from magnet class variable
print('PSU STATE FOR HCOR: ', test_hcor_mag.psu_state)

# setting magnet PSU state from magnet class variable
test_hcor_mag.psu_state = STATE.OFF
input()

# getting magnet PSU state from magnet class variable
print('PSU STATE FOR HCOR: ', test_hcor_mag.psu_state)

# setting magnet PSU state from MagnetFactory method
MF.turnOn(HCOR_PV)

# getting magnet PSU state from magnet class variable
print('PSU STATE FOR HCOR: ', test_hcor_mag.psu_state)

# setting magnet PSU state from MagnetFactory method
MF.turnOff([HCOR_PV, VCOR_PV])

# getting magnet PSU state from magnet class variable
print('PSU STATE FOR HCOR: ', test_hcor_mag.psu_state)
print('PSU STATE FOR VCOR: ', test_vcor_mag.psu_state)

```
