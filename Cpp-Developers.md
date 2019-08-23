## C++ Collaboration with CATAP
Currently there are two ways to collaborate with CATAP developers using C++:
1. Extend the C++ library for your chosen Hardware type
2. Extend the Python library by exposing your C++ contributions

We will discuss the second option in more detail in the [adding a new hardware class](../Cpp-Dev:-Adding-a-New-Hardware-Class) section. 

For now, we will lay out the coding standards for C++ developers wishing to collaborate with CATAP, and briefly list the tools and libraries we use; before showing you how to get started!

## Coding Standards
The coding standards for CATAP are primarily focussed on the programming language standards of C++ ([ISO C++](https://isocpp.org/wiki/faq/coding-standards)) as well standards defined by the developers of CATAP. The standards are a way to promote the creation of readable code whilst providing a level of consistency across developers.

### CATAP C++ Standards

#### File structure
Currently there are 8 directories for the classes in CATAP:
1. ConfigReader
2. EPICSInterface
3. Factories
4. Hardware
5. LoggingSystem
6. PV
7. PythonInterface
8. Utilities

Within these 8 directories, we have a standard directory setup of:
1. include (header (.h) files only)
2. source (cpp (.cpp) files only)
3. test (<className>Test.cpp files only)