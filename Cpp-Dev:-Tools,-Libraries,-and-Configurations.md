CATAP uses a small set of open-source tools/libraries that are industry standard for software development. We try to keep this set small to reduce the number of third-party dependencies our codebase has.

### Tools
The following list of tools are fundamental to CATAP development, and can be extended based on discussions with the CATAP development team:
  - [Boost.Test](https://www.boost.org/doc/libs/1_64_0/libs/test/doc/html/index.html): A unit testing API developed by [Boost](https://www.boost.org/), allows us to compile test executables to run on local or remote machines
  - [YAML-CPP](https://github.com/jbeder/yaml-cpp): A C++ extension to convert [YAML](https://yaml.org/) configuration files into [C++ containers](http://www.cplusplus.com/reference/stl/), ready for use in our code.
  - [Boost.Python](https://www.boost.org/doc/libs/1_64_0/libs/python/doc/html/index.html): A C++ extension developed by [Boost](https://www.boost.org/) to produce [Python](https://www.python.org/) libraries from C++ code
  - [EPICS Channel Access](https://epics.anl.gov/base/R3-14/12-docs/CAref.html): A C++ API for communicating with IOCs (I/O Controllers) using EPICS Channel Access protocol.

### Libraries
The libraries that CATAP uses are directly tied to the list of tools above, here we will list the exact libraries (with versions) that CATAP currently uses:

  - Boost libraries
  - Com and CA libraries
  - yaml-cpp library
  - Python libraries
### Configurations 