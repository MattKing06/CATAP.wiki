Now you have added all of the C++ code to CATAP for your new hardware object, it is time to define how this will be accessed by scientists and app developers via Python.

Below are some examples of the things that you will have to expose, and some of the optional extras that you can expose if you choose to do so.

CATAP will utilise the [Boost.Python framework](https://www.boost.org/doc/libs/1_64_0/libs/python/doc/html/index.html) (a C++ library for python exposure) that will wrap the C++ classes/functions/variables you have defined into Python code, ready to be used by scientists and app developers.



## Boost Python Exposure
When exposing your C++ to Python, there is some "Boiler-plate" code that will need to be included:

### DEFINES
```C++

```
## Necessary Classes to Expose

## Necessary Methods to Expose

## Necessary Variables to Expose

## Optional Extra Exposure