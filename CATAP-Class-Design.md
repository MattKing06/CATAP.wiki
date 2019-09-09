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

The PV name and PV record values for each [PVStruct](https://github.com/MattKing06/CATAP/blob/master/PV/include/PV.h) should be located in the Master Lattice YAML file which looks like this:
```YAML
controls_information: 
    PV: true
    records: RILK,SETI,GETSETI,READI,SPOWER,RPOWER
properties: 
    machine_area: C2V
    PSU: CLA-C2V-MAG-HVCOR-01
    RI_tolerance: 0.01
    degauss_tolerance: 0.1
    degauss_values: "6.0,-6.0,4.0,-4.0,3.0,-3.0,2.0,-2.0,1.0,-1.0,0.0"
    field_integral_coefficients: "0.139019971762932,0.00336644233663128"
    hardware_type: Magnet
    mag_rev_type: BIPOLAR
    mag_set_max_wait_time: 45
    mag_type: HCOR
    magnetic_length: 137
    manufacturer: Danfysik
    measurement_data_location: "\\\\\\\\\\\\\\\\fed.cclrc.ac.uk\\\\Org\\\\NLab\\\\ASTeC\\\\Projects\\\\CLARA\\\\Magnets\\\\Front end\\\\Measurement\\\\Correctors"
    name: CLA-C2V-MAG-HCOR-01
    virtual_name: VM-CLA-C2V-MAG-HCOR-01
    number_of_degauss_steps: 11
    position: 6.536928145
    serial_number: 13263
```

They are added to the parameter map [here](https://github.com/MattKing06/CATAP/blob/master/ConfigReader/include/ConfigReader.h#L81) which is used to construct the Hardware object. The PVStruct map is created in the Hardware object constuctor like [this](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Hardware.cpp#L28-L40)

Every hardware type owns a map of [PVStructs](https://github.com/MattKing06/CATAP/blob/master/Hardware/include/Hardware.h#L32) (key = PV, value = PVStruct) because they inherit the variable from the Hardware class.

A [PVStruct](https://github.com/MattKing06/CATAP/blob/master/PV/include/PV.h) is a holder for all of the information associated with an EPICS PV: 
- EVID (event ID, assigned by EPICS)
- CHID (channel ID, assigned by EPICS)
- fullPVName (e.g `CLA-C2V-MAG-HCOR-01`)
- pvRecord (e.g `READI`)
- COUNT (assigned by EPICS)
- MASK (currently assigned by factory, should be assigned by EPICS in future)
- CHTYPE (channel type e.g DBR_DOUBLE)
- MonitorCHTYPE (time-stamped version of channel type e.g DBR_TIME_DOUBLE)
- updateFunction (function pointer used for monitor call-backs)
- epicsTimeStamp (time stamp used by EPICS when PV is used for monitoring)
- monitor (boolean dictating whether PV is monitor or not)

In the setup method of MagnetFactory, we pass the PVStruct through to [EPICSMagnetInterface methods](https://github.com/MattKing06/CATAP/blob/master/Factories/source/MagnetFactory.cpp#L100), which will allow us to set up the correct channels using EPICS.

Since these methods will be used by all Hardware types, they are contained in the [EPICSInterface class](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSInterface.cpp#L18), which EPICSMagnetInterface inherits from; giving it access to these more general EPICS methods.

Again, becaused we are passing the PVStruct by reference, once they are setup by EPICSInterface, they can be accessed from the Magnet class using `getPVStructs()`. Allowing us to access the necessary PV information we need.

#### Update functions

When EPICSInterface creates a subscription for a PV, it needs two things: a Hardware object, and an updateFunction.
The update function is what will be called when the value of the PV e.g `CLA-C2V-MAG-HCOR-01:GETI` changes, and the Hardware object is the owner of the PVStruct you want EPICS to subscribe to.

An update function will take one argument, EPICS calls it an `event_handler_args`, which contains 2 important things:
- `args.usr` (the Hardware object you passed it in the `createSubscription` method)
- `args.dbr` (the new value of the PV that you are subscribed to)

In the case of a magnet, the `args.usr` is re-cast as a Magnet object. We can then use this to set a magnet member variable to the value of `args.dbr`. 

It is often easier to use a method that takes the pvStruct and sets the updateFunction in an `if/else` block like [this](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSMagnetInterface.cpp#L23-L42)

In the case of GETI, a Magnet will have a member variable `current` so the code looks like this:

##### Non-timestamped update
```C++
/** IN EPICSMagnetInterface->updateCurrent **/
Magnet* recastMagnet = static_cast<Magnet*>(args.usr);
//in-place cast from DBR_DOUBLE to double
recastMagnet->setCurrent(*(double*)(args.dbr));

```
##### Timestamped update
```C++
/** IN EPICSMagnetInterface->updateCurrent **/
Magnet* recastMagnet = static_cast<Magnet*>(args.usr);
const struct dbr_time_double* pTD = (const struct dbr_time_double*)(args.dbr);
//set time parameter of PVStruct to time-value from EPICS
recastMagnet->pvStructs.at("GETSETI").time = pTD->stamp;
//set current variable of Magnet to value from EPICS
recastMagnet->setCurrent(pTD->value);
```

