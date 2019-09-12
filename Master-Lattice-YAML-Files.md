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
In the `controls_information` part of the YAML file we have `PV` and `records`. `PV` is boolean field that essentially  tells us whether the hardware should connect to an EPICS PV. If `PV` is true, then the ConfigReader class will use the `name` or `virtual_name` field entry as the PV name.

`records` is a string field which lists the PV records that will be used when setting/getting/monitoring values from EPICS (the bit after the ":" in <PV-NAME>:<RECORD>). These will be split by comma in [Hardware](https://github.com/MattKing06/CATAP/blob/master/Hardware/source/Hardware.cpp#L28-L40) to create a pvStruct for each record.
  
#### Properties
In the `properties` part of the YAML file we have all of the other necessary information for the piece of hardware. These fields are used by other processes (Simulations, Databases, etc.) that CATAP is not concerned with. They represent offline information that should still be defined in your hardware class, but not to be manipulated via CATAP. The only fields that CATAP uses directly are `name`, `virutal_name`, and `hardware_type`.

#### Hardware YAML Templates
Each piece of hardware should also have a template file that contains mandatory fields which must be defined in all YAML files of that type. For example, the template for Magnets is in a file called `Magnet.yaml` which looks like this:
```YAML
controls_information:
    PV: true, false
    records: RILK,READI,SETI,GETSETI,SPOWER,RPOWER
properties:
    machine_area: UNDEFINED
    hardware_type: Magnet
    name: UNDEFINED
    position: UNDEFINED
    manufacturer: UNDEFINED
    serial_number: UNDEFINED
    mag_type: HCOR,VCOR,DIP,QUAD,SOL,BSOL
    mag_rev_type: BIPOLAR,NR
    RI_tolerance: UNDEFINED
    number_of_degauss_steps: UNDEFINED 
    degauss_values: UNDEFINED
    degauss_tolerance: UNDEFINED
    mag_set_max_wait_time: UNDEFINED
    field_integral_coefficients: UNDEFINED
    magnetic_length: UNDEFINED
    PSU: UNDEFINED
```
The fields in the specific hardware file will be cross-checked with the template file to check that they exist [here](https://github.com/MattKing06/CATAP/blob/master/ConfigReader/source/ConfigReader.cpp#L90-L108).

#### Filling the Hardware Map
Finally, the parameter map is used to construct the hardware object [here](https://github.com/MattKing06/CATAP/blob/master/ConfigReader/include/ConfigReader.h#L81-L88). Once the hardware object has been constructed, it is placed into the hardware map (passed by reference to [ConfigReader function](https://github.com/MattKing06/CATAP/blob/master/ConfigReader/include/ConfigReader.h#L92)) ready to be accessed by the factory from which the function was called, like [this](https://github.com/MattKing06/CATAP/blob/master/Factories/source/MagnetFactory.cpp#L59-L69).