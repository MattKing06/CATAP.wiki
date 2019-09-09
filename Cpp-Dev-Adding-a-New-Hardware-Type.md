Below are the classes which you will have to create to implement a new Hardware type

### Master Lattice YAML file
All of the important information for a specific piece of hardware should be located in a Master Lattice YAML file. For example, the Corrector Magnet CLA-C2V-MAG-HCOR-01 has a YAML file of the form:
```YAML
controls_information: 
    PV: true
    records: RILK,SETI,GETSETI,READI,SPOWER,RPOWER
properties: 
    machine_area: C2V
    PSU: CLA-C2V-MAG-HVCOR-01
    RI_tolerance: 0.01
    degauss_tolerance: 0.1
    degauss_values: "6.0,-6.0,4.0,-4.0,3.0,-3.0,2.0,-2.0,1.0,-1.0,0.0"
    field_integral_coefficients: "0.139019971762932,0.00336644233663128"
    hardware_type: Magnet
    mag_rev_type: BIPOLAR
    mag_set_max_wait_time: 45
    mag_type: HCOR
    magnetic_length: 137
    manufacturer: Danfysik
    measurement_data_location: "\\\\\\\\\\\\\\\\fed.cclrc.ac.uk\\\\Org\\\\NLab\\\\ASTeC\\\\Projects\\\\CLARA\\\\Magnets\\\\Front end\\\\Measurement\\\\Correctors"
    name: CLA-C2V-MAG-HCOR-01
    virtual_name: VM-CLA-C2V-MAG-HCOR-01
    number_of_degauss_steps: 11
    position: 6.536928145
    serial_number: 13263
```
Note that there are two parts to this file: `controls_information` and `properties`. The sections below describe the 
two parts and what they are used for in CATAP.

#### Controls Information
In the `controls_information` part of the YAML file we have `PV` and `records`. `PV` is boolean field that essentially  tells us whether the hardware should connect to an EPICS PV. If `PV` is true, then the ConfigReader class will use the `name` or `virtual_name` field entry as the PV name
#### Properties

### Hardware class
#### Header
#### Source
#### Test
#### CMakeLists
### EPICS Interface class
#### Header
#### Source
#### Test
#### CMakeLists
### Factory class
#### Header
#### Source
#### Test
#### CMakeLists
### PythonInterface Exposure
#### Classes
#### Functions
#### Variables