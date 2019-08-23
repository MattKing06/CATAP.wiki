As mentioned on the home page, CATAP is the _Controls Abstraction To Accelerator Physicists_.

## **What does that mean?**

The CLARA controls system at Daresbury Laboratory uses EPICS (Experiment Physics and Industrial Controls System) to communicate between physicists in the control room, and mechanical hardware components making up the accelerator. 

Physicists may want to create scripts to perform standard setup procedures (i.e. turn on some set of components). 
This can result in various scripts, some used for turning on RF, some turning on Magnets etc. 

CATAP aims to standardize these often-used procedures so that the complexity and effort is hidden from the script-writer.

CATAP is also equipped with a suite of tests for each class it contains, improving the reliability of the procedures without the effort on testing being passed onto the script-writer.

That way, if anything causes an error, CATAP is the only software that needs fixing, not countless scripts in countless places! 
