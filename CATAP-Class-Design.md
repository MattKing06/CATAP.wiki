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

[[images/catap-cpp-workflow-retrieve-parameter-map.PNG]]

[HardwareFactory](https://github.com/MattKing06/CATAP/blob/master/Factories/source/HardwareFactory.cpp#L17) setup will take an argument to dictate which specific hardware we want to set up. The setup method for [MagnetFactory](https://github.com/MattKing06/CATAP/blob/master/Factories/source/MagnetFactory.cpp#L82) is called with the `version` argument (for now this is not used, but would specify a version of the Master Lattice to read from).




