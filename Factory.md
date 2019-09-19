## CMakeLists
Firstly, create your source, header, and test files. Then you can add them to the CMakeLists.txt in `CATAP/Factories/CMakeLists.txt`.

```CMake
# Inside EPICSInterface/CMakeLists.txt
message( "Processing EPICS Interface source files...")
set( SOURCE_FILES
    source/HardwareFactory.cpp
    source/MagnetFactory.cpp
    source/NewHardwareFactory.cpp
)

set( INCLUDE_FILES
    include/HardwareFactory.h
    include/MagnetFactory.h 
    include/NewHardwareFactory.h
)

set( TEST_FILES
    HardwareFactoryTest.cpp
    MagnetFactoryTest.cpp
    NewHardwareFactoryTest.cpp
)
...
```

## Factory Class Files

A Factory class will be responsible for creating, connecting (to EPICS), and storing the hardware objects you want to create. It will also be able to access all of the hardware objects that are created. This makes the Factory an ideal class for performing functions on multiple hardware objects at once!

## Header

### Member Variables
There are a few member variables worth noting in the Factory class: `isVirtual`, `configReader`, and the map to store your hardware objects `hardwareMap`.

#### isVirtual
This is a boolean variable that is given to the constructor of the Factory class. It allows the configReader to determine which name to use from the Master Lattice YAML file. The below snippet demonstrates what happens when the configReader parses the YAML file: 
```C++
/*Passing isVirtual when constructing the configReader member of Factory*/

/*In Factory Constructor*/
void MagnetFactory::MagnetFactory(/*isVirtual=*/true)
{
  /*...*/
  isVirtual = isVirtual;
  // call to configReader constructor
  reader = ConfigReader("Magnet", isVirtual);
}
/*Inside configReader constructor*/
ConfigReader::ConfigReader(const std::string &hardwareType, const bool &isVirtual) : 
/*initialise configReader.isVirtual to isVirtual value from magnetFactory*/ isVirtual(isVirtual),
hardwareFolder(hardwareType)
{
	yamlFileDestination = MASTER_LATTICE_FILE_LOCATION + SEPARATOR + hardwareFolder;
	initialiseFilenameAndParsedStatusMap();

}

/*Inside ConfigReader.cpp extractControlsInformationIntoPair function*/
if (controlsInformation["PV"].as<bool>())
	{
		std::string controlRecords = controlsInformation["records"].as<std::string>();
		boost::trim_left(controlRecords);
		std::pair<std::string, std::string> pvAndRecordPair;
                /*decide which name to use when constructing pvStructs*/
		if (this->isVirtual)
		{
			pvAndRecordPair = std::make_pair(configInformationNode["properties"]["virtual_name"].as<std::string>(), controlRecords);
		}
		else
		{
			pvAndRecordPair = std::make_pair(configInformationNode["properties"]["name"].as<std::string>(), controlRecords);
		}
		return pvAndRecordPair;
	}
```

By creating PVs that use the `virtual_name` of the hardware, we are only able to communicate with the Virtual Accelerator. If `isVirtual` is set to False, then we will only be able to access PVs that are on the real VELA/CLARA Accelerator.

#### configReader

In the context of a hardwareFactory, the configReader member `reader` will set up all hardware objects that are defined by Master Lattice YAML files. It will fill the hardwareMap (passed by reference) with constructed objects, ready to be used throughout the Factory class.

#### hardwareMap

The hardwareMap is the holder of all the hardware objects created from the Master Lattice YAML files within your hardware directory. Once you have defined your Hardware class you will be able to create the hardwareMap `std::map<std::string, Hardware> hardwareMap`. 

It contains key,value pairs where the key is the PV name (`CLA-C2V-MAG-HCOR-01`) and the value being the hardware object associated with that name (`Magnet`).

The hardwareMap will be used to access individual/multiple hardware objects to perform tasks on them via the factory member functions. See the snippet of `MagnetFactory::getCurrents(std::vector<std::string> magNames)` below:
```C++
std::map<std::string, double> MagnetFactory::getCurrents(const std::vector<std::string>& names)
{
	std::map<std::string, double> currents;
	for (auto name : names)
	{
                // searching the keys of magnetMap for the names in the vector.
		double current = magnetMap.find(name)->second.getCurrent();
		currents[name] = current;
	}
	return currents;
}
```



### Member Functions
We will define 2 types of functions in the Factory class header: a `setup` function, and Hardware related functions.
The example of a MagnetFactory header file can be found [here](https://github.com/MattKing06/CATAP/blob/master/Factories/include/MagnetFactory.h).

#### Populate Hardware Map

#### Setup Function
To be able to  

## Source 

## Test