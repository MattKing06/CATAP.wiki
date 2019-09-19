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