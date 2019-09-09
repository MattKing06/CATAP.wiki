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

