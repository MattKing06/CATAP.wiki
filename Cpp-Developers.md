## C++ Collaboration with CATAP
Currently there are two ways to collaborate with CATAP developers using C++:
1. Extend the C++ library for your chosen Hardware type
2. Extend the Python library by exposing your C++ contributions

We will discuss the second option in more detail in the [adding a new hardware class](./Cpp-Dev:-Adding-a-New-Hardware-Class) section. 

For now, we will lay out the coding standards for C++ developers wishing to collaborate with CATAP, and briefly list the [tools and libraries](./Cpp-Dev:-Tools,-Libraries,-and-Configurations) we use; before showing you [how to get started!](./Cpp-Dev:-Setting-Up-a-Development-Environment)

***

## Coding Standards
The coding standards for CATAP are primarily focussed on the programming language standards of C++ ([ISO C++](https://isocpp.org/wiki/faq/coding-standards)) as well standards defined by the developers of CATAP. The standards are a way to promote the creation of readable code whilst providing a level of consistency across developers.

### CATAP C++ Standards
The CATAP C++ Standards are a general guideline for developers, if at any time a standard is too restrictive or cannot be adhered to, it should be discussed with the other CATAP developers to see if it is necessary to change the standards listed below.

***

#### File structure
Currently there are 8 directories for the classes in CATAP:
1. [ConfigReader](https://github.com/MattKing06/CATAP/tree/master/ConfigReader)
2. [EPICSInterface](https://github.com/MattKing06/CATAP/tree/master/EPICSInterface)
3. [Factories](https://github.com/MattKing06/CATAP/tree/master/Factories)
4. [Hardware](https://github.com/MattKing06/CATAP/tree/master/Hardware)
5. [LoggingSystem](https://github.com/MattKing06/CATAP/tree/master/LoggingSystem)
6. [PV](https://github.com/MattKing06/CATAP/tree/master/PV)
7. [PythonInterface](https://github.com/MattKing06/CATAP/tree/master/PythonInterface)
8. [Utilities](https://github.com/MattKing06/CATAP/tree/master/Utilities)

Clicking one of the links above you can see, within these 8 directories, we have a standard directory setup of:
1. include (header (.h) files only)
2. source (cpp (.cpp) files only)
3. test (<className>Test.cpp files only)

This file structure is typical for software development, and gives you a hint as to where the files you are looking for may be.

***

#### Files
The following list of policies are concerned with the general conventions of source code files for CATAP:
1. All .cpp files must have an associated .h file and <class-name>Test.cpp file, located in their appropriate folders.
2. Once these files have been added to the codebase, the CMakeLists for that folder need to updated to include the new files
3. Header files (.h) should generally contain no more than one class definition (unless deemed otherwise by CATAP developers)
4. At the top of all header files, commented, should be: Class name, Class Description, Author, Date Authored, and Licence. Followed by the `#include` for that header, forward declarations for classes, typedefs, and finally the class definition.
5. All header files must contain #ifndef blocks ([include guards](https://www.learncpp.com/cpp-tutorial/header-guards/))
5. Unless an `#include` is necessary for the header (.h) to compile successfully, it should be added to the .cpp file. This ensures that when we include the header, we are only including necessary headers.

***

#### Naming Conventions

Names should be descriptive and meaningful, but not too long (say <20 characters).

Constants (including static const members)
  - All upper case. Internal words separated by underscore: `CA_PEND_IO_TIMEOUT`

Classes, namespaces, structs, enums (and enum values) and typedefs
  - PascalCase (First letter upper case, then lower case): `MagnetFactory`. With the exception of any class containing EPICS in the title. EPICS is an acroynym, let's keep it that way: `EPICSInterface`
  - Variable names for containers (Maps, Vectors, Tuples) should include the container type at the end of the variable name: `magnetMap, pvNameAndRecordVector`. This makes it easier for the developer to understand what you are doing with the container.

Function Names
  - function names will be in camelCase (starting with a lower case character and capital for each later word): `putValue(const int& value)`

Variable Names / Type Prefixes
  - variables will be given sensible descriptive names. Type prefixes will not be used (`s_name` for a string containing a name). 
  - variable names in CATAP are camelCase: `std::map<std::string, std::string> allowedHardwareTypes`

Local variables used as integer loop counters
  - As an exception, these may use very short names like i, j, count etc. `for( int count = 0; count < 5; count ++ )`

