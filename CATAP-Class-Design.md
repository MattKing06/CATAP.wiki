Before adding your own Hardware classes to CATAP, you may want to understand the structure of the classes that already exist and how they work together.

The following example will produce an interface for controlling a magnet. In this example there are 7 key classes that are used to create a magnet controller:
- ConfigReader (general parsing of Master Lattice YAML files)
- HardwareFactory (general factory functionality)
- EPICSInterface (general EPICS functionality)
- MagnetFactory (specific factory for creating magnet)
- EPICSMagnetInterface (inherits from EPICSInterface, specific interface for magnet)
- Hardware (general hardware functionality)
- Magnet (inherits from Hardware)

Below are schematics that show the interactions between the above classes. The first step is to retreive a map of parameters from the Master Lattice YAML file ready to be used by the MagnetFactory class:

#### Retrieving Master Lattice parameters to construct Magnet

[[images/catap-cpp-workflow-retrieve-parameter-map.PNG]]

[HardwareFactory](https://github.com/MattKing06/CATAP/blob/master/Factories/source/HardwareFactory.cpp#L17) setup will take an argument to dictate which specific hardware we want to set up. The setup method for [MagnetFactory](https://github.com/MattKing06/CATAP/blob/master/Factories/source/MagnetFactory.cpp#L82) is called with the `version` argument (for now this is not used, but would specify a version of the Master Lattice to read from).

MagnetFactory is concerned with retreiving parameters from the Master Lattice and using them to construct a [Magnet](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Magnet.cpp#L14) object. 

This is done by [passing a magnetMap](https://github.com/MattKing06/CATAP/blob/master/Factories/source/MagnetFactory.cpp#L59) (key = Magnet PV, value = Magnet object) to the ConfigReader class where the Magnet object is created and inserted into the magnetMap (see ConfigReader method [here](https://github.com/MattKing06/CATAP/blob/master/ConfigReader/include/ConfigReader.h#L62)). 

Since we have passed the magnetMap (a member variable of MagnetFactory) to ConfigReader by reference, the magnet objects that are created in ConfigReader can now be used by MagnetFactory; which will now [set up their connections to EPICS](https://github.com/MattKing06/CATAP/blob/master/Factories/source/MagnetFactory.cpp#L97).

#### Setting up EPICS connections for Magnets

[[images/catap-cpp-workflow-setting-up-epics-connections.PNG]]

Now that we have a full magnetMap, we can begin to use the [EPICSMagnetInterface](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSMagnetInterface.cpp#L14) owned by the [Magnet](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Magnet.cpp#L31) object to set up connections to the Magnet PVs.

Every hardware type owns a map of [PVStructs](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Hardware.cpp#L33) (key = PV, value = PVStruct).

A PVStruct is a holder for all of the information associated with an EPICS PV: 
- EVID (event ID, assigned by EPICS)
- CHID (channel ID, assigned by EPICS)
- fullPVName (e.g `CLA-C2V-MAG-HCOR-01`)
- pvRecord (e.g `READI`)
- COUNT (assigned by EPICS)
- MASK (assigned by EPICS)
- CHTYPE (channel type e.g DBR_DOUBLE)
- MonitorCHTYPE (time-stamped version of channel type e.g DBR_TIME_DOUBLE)
- updateFunction (function pointer used for monitor call-backs)
- epicsTimeStamp (time stamp used by EPICS when PV is used for monitoring)
- monitor (boolean dictating whether PV is monitor or not)

In the setup method of MagnetFactory, we pass the PVStruct through to [EPICSMagnetInterface methods](https://github.com/MattKing06/CATAP/blob/master/Factories/source/MagnetFactory.cpp#L100), which will allow us to set up the correct channels using EPICS.

Since these methods will be used by all Hardware types, they are contained in the [EPICSInterface class](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSInterface.cpp#L18), which EPICSMagnetInterface inherits from; giving it access to these more general EPICS methods.

Again, becaused we are passing the PVStruct by reference, once they are setup by EPICSInterface, they can be accessed from the Magnet class using `getPVStructs()`. Allowing us to access the necessary PV information we need.

