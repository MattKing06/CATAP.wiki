Now you have added all of the C++ code to CATAP for your new hardware object, it is time to define how this will be accessed by scientists and app developers via Python.

Below are some examples of the things that you will have to expose, and some of the optional extras that you can expose if you choose to do so.

CATAP will utilise the [Boost.Python framework](https://www.boost.org/doc/libs/1_64_0/libs/python/doc/html/index.html) (a C++ library for python exposure) that will wrap the C++ classes/functions/variables you have defined into Python code, ready to be used by scientists and app developers.



## Boost Python Exposure
When exposing your C++ to Python, there is some "Boiler-plate" code that will need to be included:

### DEFINES

### Includes
Below is a list of the headers that you should include when exposing your C++ hardware class to Python:
- The header of your hardware class
- `<boost/python.hpp>`
- `<boost/python/suite/indexing/map_indexing_suite.hpp>`
- `<boost/python/suite/indexing/vector_indexing_suite.hpp>`
- `<boost/python/enum.hpp>`

Any other headers you choose to include should only be used explicitly within your exposure to reduce redundancies.
## Necessary Classes to Expose
There are 3 classes that you will have to expose:
- The hardware class you have created
- The factory class for that hardware object
- The EPICS Interface for that hardware object

### Class Exposure
When exposing a class, for example a Magnet, you will write:
```C++
boost::python::class_<Magnet>("Magnet", boost::python::no_init);
```
The `boost::python::class_` part tells Boost.Python that you want to expose this as a Python class.
The `<Magnet>` part tells Boost Python the Type of the class you want to expose so it can access methods/variables from that class etc.
The `("Magnet", boost::python::no_init)` part tells Boost Python what you want your class to be referred to as in Python (in this case we want it to be called Magnet) and the `boost::python::no_init` tells Boost Python that this class does not need a list of arguments to be initialized.

### Function Exposure


### Variable Exposure

## Optional Extra Exposure