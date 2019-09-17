## CMakeLists
The CMakeLists for Hardware objects can be found [here](https://github.com/MattKing06/CATAP/blob/master/Hardware/CMakeLists.txt). When you add a new hardware object, simply add the names of the files you have created (source, header, and test) to the following section of the `CMakelists.txt` like so:

```CMake
# in Hardware/CMakeLists.txt #
message( "Processing Hardware source files...")
set( SOURCE_FILES
    source/Hardware.cpp
    source/Magnet.cpp
    source/YourNewHardwareObject.cpp
)

set( INCLUDE_FILES
    include/Hardware.h
    include/Magnet.h
    include/YourNewHardwareObject.h
)

set( TEST_FILES
	HardwareTest.cpp
	MagnetTest.cpp
        YourNewHardwareObjectTest.cpp
	)

# rest of CMakeLists.txt
```

This will allow CMake to package your new hardware object code into the Hardware package ready for compilation.

You will then have to Configure and Generate (using the CMake GUI) to generate your new Visual Studio solution. Instructions for this can be found in the "Configuring with CMake" section of [this page](https://github.com/MattKing06/CATAP/wiki/Cpp-Dev-Setting-Up-a-Development-Environment)

## Hardware Class Files

For the ConfigReader to construct the hardware object from its Master Lattice YAML file, we must first define the Hardware object itself. 
## Header
We start by defining the member variables and functions for the hardware object in a header file. The example of the Magnet hardware object header can be found [here](https://github.com/MattKing06/CATAP/blob/master/Hardware/include/Magnet.h).

#### Inheritance

Every hardware object that is created should be a child of the general [Hardware class](https://github.com/MattKing06/CATAP/blob/master/Hardware/include/Hardware.h). The general hardware class allows us to define functions and variables that are used by all the hardware objects that are created.

For example, every hardware object will have the variables `hardwareType`, `hardwareName`, `machineArea`, and a map of `PVStructs`. The values of these variables are set in the [Hardware constructor](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Hardware.cpp#L9-L42), which will be called by the constructor of your hardware object automatically upon construction, like [this](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Magnet.cpp#L15).

#### Member variables and Functions
As you can see in the magnet example, the member variables of the class can be split into two groups which we will call offline and online. 

Offline variables are those that are defined in the `properties` section of the Master Lattice YAML file. They cannot be changed via the hardware class and are accessed using getter methods i.e. `getMagneticLength()`.

Online variables are associated with the PVs that exist in the `controls_information` section of the Master Lattice YAML file. These variables are changed by the EPICSInterface using setter methods and can be accessed again using getter methods. 

For the Magnet class, the Online variables are: `current`, `psuState`, `RICurrent`, and `ilkState`. Additionally, we can set values for EPICS PVs using `caput` calls from the EPICSInterface. 

For this, a distinction has been made in the method names; `setCurrent` will set the magnet's current variable, and `setEPICSCurrent` will perform a `caput` to the magnet's `SETI` PV on the controls system. Which in turn will update the magnet's current variable as well.

#### EPICS Interface 

One of the member variables of the hardware object is an interface to EPICS. The details of this will be covered in more detail in the [EPICS Interface](./EPICS-Interface) section of the documentation but there are few things worth noting here first.

1. The EPICSInterface is wrapped up in something called a `shared_pointer`. This simply allows us to keep the EPICSInterface variable alive for as long as the hardware object is alive, and it will be destroyed when the hardware object is destroyed as well. See the EPICSInterface for the Magnet class [here](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Magnet.cpp#L31).
More information on Boost shared pointers can be found [here](https://www.boost.org/doc/libs/1_64_0/libs/smart_ptr/shared_ptr.htm)

2. The EPICSInterface is used directly by the hardware object to call `caput` which will set the values of PVs. You can find these uses in methods with names like `setEPICSValue`; such as [here](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Magnet.cpp#L93-L106).

3. The EPICSInterface variable in the hardware object is an EPICSInterface that is specific to that object. It will contain the methods necessary to interact with the PVs associated with that hardware object. 
For example, a magnet object has a [EPICSMagnetInterface](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSMagnetInterface.cpp) that presents the functions to call when interacting with EPICS PVs for a Magnet i.e. [updateCurrent](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSMagnetInterface.cpp#L44-L74), and [setNewCurrent](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSMagnetInterface.cpp#L163-L168).

## Source

The source (.cpp) file for your hardware object will describe how the object itself is constructed and what the member functions actually do. For the majority of hardware objects, the source will describe the getter, setter, and EPICS setter methods defined in the header.

#### Constructor

The constructor will take two arguements: `paramsMap` and `isVirtual`. 

The `paramsMap` is a map (key = parameter name, value = parameter value) that contains the parameters gathered from the Master Lattice YAML file

From the `paramsMap`, the constructor can set the values for all of the member variables defined in the hardware object like [this](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Magnet.cpp#L14-L40).

`paramsMap` is also passed as an arugment to the parent constructor(general Hardware class) where it is used to construct the map of PVStructs, set the hardware name, type, and machine area; like [this](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Hardware.cpp#L9-L42).

`isVirtual` is a boolean value that dictates whether the object should use Virtual EPICS PV names for the virtual VELA-CLARA accelerator, or the EPICS PV names from the real VELA-CLARA controls system.

#### Getter, Setter, and EPICS setter Methods

Getter methods: _return the variable_ 
```C++
double getCurrent()
{ return current; }
```

Setter methods: _takes an argument to set the variable to and returns nothing_
```C++
void setCurrent(const double& value)
{ current = value; }
```

EPICS setter methods: _takes an argument to set EPICS PV to using the EPICS Interface and returns nothing_
```C++
void setEPICSCurrent(const double& value)
{ 
  // find the PVStruct associated with the PV you want to set.
  pvStruct setIPVStruct = pvStructs.at("SETI").second;
  //.first will return the PV record name (i.e. "SETI")
  //.second will return the PV struct itself
  // pass the value and pvStruct to EPICSInterface to set the PV value.
  epicsInterface->setNewCurrent(value, setIPVStruct);
}
```

## Test

Unit tests are a vital part of any codebase, they help ensure that any new changes do not cause unforeseen side-effects in functionality.

CATAP uses the Boost Unit Test framework to conduct unit tests on all of the classes created. Unit tests for your new hardware object are mandatory, and must contain at least one test case (even if it seems like a trivial test!).

A unit test should only be concerned with the class it is testing. For example, if you are writing a test for your hardware class, it would not be recommended to use the ConfigReader class directly to read in the Master Lattice YAML file. 

Instead, you should create a `testParamMap` that contains the key and value pairs you want to use, and pass them directly to the hardware object constructor.

#### Example Unit Test

For this example, we will write a test case that constructs a hardware object and then checks that the member variables have been assigned the expected values. See the unit test code block below:

```C++
// tell the compiler that we want to create a test
#define BOOST_TEST_MODULE MagnetTest

//Boost includes
#include <boost/bind.hpp>
#include <boost/test/parameterized_test.hpp>
#include <boost/test/included/unit_test.hpp>

//Standard library includes
#include <iostream>
#include <map>
#include <string>

//CATAP includes
#include <Magnet.h>

//Begin Test Suite
BOOST_AUTO_TEST_SUITE(MagnetTestSuite)

// This test case calls default constructor and checks that 
// hardwareName is empty, and that pvStructs are empty.
BOOST_AUTO_TEST_CASE(create_empty_magnet_test)
{
  Magnet testMagnet = Magnet();
  BOOST_CHECK_EQUAL(testMagnet.getHardwareName().c_str(), "");
  std::map<std::string, pvStruct> testPVStructMap = testMagnet.getPVStructs();
  BOOST_CHECK_EQUAL(testPVStructMap.empty(), true);
}

// tell compiler that test suite related code is over.
BOOST_AUTO_TEST_SUITE_END()
```

