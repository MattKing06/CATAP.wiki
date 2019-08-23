CATAP uses a small set of open-source tools/libraries that are industry standard for software development. We try to keep this set small to reduce the number of third-party dependencies our codebase has.

### Tools
The following list of tools are fundamental to CATAP development, and can be extended based on discussions with the CATAP development team:
  - [Boost.Test](https://www.boost.org/doc/libs/1_64_0/libs/test/doc/html/index.html): A unit testing API developed by [Boost](https://www.boost.org/), allows us to compile test executables to run on local or remote machines.
  - [YAML-CPP](https://github.com/jbeder/yaml-cpp): A C++ extension to convert [YAML](https://yaml.org/) configuration files into [C++ containers](http://www.cplusplus.com/reference/stl/), ready for use in our code.
  - [Boost.Python](https://www.boost.org/doc/libs/1_64_0/libs/python/doc/html/index.html): A C++ extension developed by [Boost](https://www.boost.org/) to produce [Python](https://www.python.org/) libraries from C++ code.
  - [EPICS Channel Access](https://epics.anl.gov/base/R3-14/12-docs/CAref.html): A C++ API for communicating with IOCs (I/O Controllers) using EPICS Channel Access protocol.
  - [CMake](https://cmake.org/): A platform-independent configuration manager to set up your development environment through the use of text files called CMakeLists.
### Libraries
The libraries that CATAP uses are directly tied to the list of tools above, here we will list the exact libraries (with versions) that CATAP currently uses:

  - [Boost 1.64.0 libraries](https://www.boost.org/users/history/version_1_64_0.html): `boost-unit_test_framework`, `boost-filesystem`, `boost-python3`, `boost-python`
  - [EPICS base-3.14.12.5](https://epics.anl.gov/base/R3-14/12.php): `Com`, `ca`
  - [yaml-cpp library](https://github.com/jbeder/yaml-cpp): `yaml-cpp`
  - [Python 3.6.7 libraries](https://www.python.org/downloads/release/python-367/): `python3`, `python3_d`

Depending on the configuration of CATAP you wish to work with (Release/Debug/Shared/Static), the flavour of the above libraries will vary. Below is a description of how the configuration you choose affects the libraries CATAP will use.

The process of setting up the correct configuration for your build is handled by CMake, so it's advised to build the complete set of flavours available for each library, and let CMake do the rest of the work!

### Configurations 
