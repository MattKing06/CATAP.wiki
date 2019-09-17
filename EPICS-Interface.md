As mentioned in the [Hardware class](./Hardware-Class) section of this documentation, a hardware object needs an EPICSInterface variable to monitor, set, and get EPICS PVs.

## Header

We start by defining the member variables and functions for the EPICS Interface in a header file. The example of the EPICSMagnetInterface header can be found [here](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/include/EPICSMagnetInterface.h)

#### Inheritance
Every EPICS interface object that is created should be a child of the general [EPICSInterface class](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/include/EPICSInterface.h). The general EPICSInterface class allows us to define functions and variables that are used by all EPICS interface objects that are created.

For example, every EPICS interface object will have the functions `retrieveCHID(pvStruct &pvStruct)` and `createSubscriptions(Hardware &hardware, pvStruct &pvStruct)`.

These functions can then be called from any EPICS interface object that is created. These functions belong to the general EPICS interface object because, conceptually, every type of EPICS interface will need access to these functions; by defining them here, we reduce code duplication across multiple EPICS interface objects.

To inherit from EPICSInterface, your specific EPICS interface object should have a definition that looks like [this](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/include/EPICSMagnetInterface.h#L15) and a constructor that looks like [this](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSMagnetInterface.cpp#L14).

#### Member Functions
The role of your EPICS interface object will be to provide functions that essentially set and update values for PVs using [EPICS channel access](https://epics.anl.gov/base/R3-14/12-docs/CAref.html).

#### Functions for setting PV values

Functions for setting PV values are the simplest to explain since they take 2 arguments that are intuitive: a value, and a `pvStruct`. The pvStruct provides information telling EPICS which PV we want to set, and the value argument is just the value we wish to set the PV to. (An example of this is [`setNewCurrent(value, pvStruct)`](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSMagnetInterface.cpp#L163-L168) in EPICSMagnetInterface.)

#### Functions for monitoring PV values

Functions for updating PV values are a bit more complicated. They take a `const struct event_handler_args` as their argument. An `event_handler_args` struct is an EPICS object that holds some vital information used for monitoring PV values so that we can perform actions when they change. 

The `event_handler_args` type is defined as such (more information [here](https://epics.anl.gov/base/R3-14/8-docs/CAref.html#Channel)): 

``` C
typedef struct event_handler_args {
    void            *usr;   /* user argument supplied with request (your Hardware object) */
    chanId          chid;   /* channel id */
    long            type;   /* the type of the item returned */ 
    long            count;  /* the element count of the item returned */
    const void      *dbr;   /* a pointer to the item returned (value of the PV) */
    int             status; /* ECA_XXX status of the requested op from the server */
} evargs;
```

When we create the subscription using [`EPICSInterface::createSubscription`](https://github.com/MattKing06/CATAP/blob/master/EPICSInterface/source/EPICSInterface.cpp#L65-L73) we pass arguments to the `ca_create_subscription` function that are then used to define the members of the `event_handler_args` struct.

The 2 important members that get set are `(void*)&hardware` and `pvStruct.updateFunction`. The function that takes `event_handler_args` as an argument will be set to the `pvStruct.updateFunction` and the `event_handler_args` struct member variable `void *usr` will become our `(void*)&hardware`.

By setting `void *usr` to a hardware object, it allows us to set the values of member variables for that hardware object. For example, see this snippet of the updateFunction `updateCurrent` defined in the EPICSMagnetInterface class:

```C++
void EPICSMagnetInterface::updateCurrent(const struct event_handler_args args)
{
   // ... 
	else if (args.type == DBR_DOUBLE)
	{
                // checking the status of monitoring is ECA_NORMAL
		MY_SEVCHK(args.status);
                // recast the hardware object held by args.usr as a Magnet object
		Magnet* recastMagnet = static_cast<Magnet*>(args.usr);
                // we now have access to Magnet function setCurrent
                // and we set it to the value held by args.dbr (returned value of the PV).
                // since args.dbr is a DBR_DOUBLE, we must recast it as a double to set the magnet current variable
		recastMagnet->setCurrent(*(double*)(args.dbr));
		messenger.printDebugMessage("GETSETI VALUE FOR " + recastMagnet->getHardwareName() + ": " + std::to_string(*(double*)(args.dbr)));
	}

  // ...
}
```
This function will be assigned to the [`updateFunction`](https://github.com/MattKing06/CATAP/blob/master/PV/include/PV.h#L21) variable for a pvStruct within the Factory setup procedure like this:
```C++
/* INSIDE MAGNETFACTORY SETUP PROCEDURE */
		for (auto &pv : magPVStructs)
		{
                        /* setting up other pvStruct variables...*/
			magnet.second.epicsInterface->retrieveUpdateFunctionForRecord(pv.second);
			/* ... */
                        if (pv.second.monitor)
			{
                          /* create subscription will use pvStruct.updateFunction variable */
			  magnet.second.epicsInterface->createSubscription(magnet.second, pv.second);
			}

/* INSIDE MAGNET EPICS INTERFACE retrieveUpdateFunctionForRecord FUNCTION */
void EPICSMagnetInterface::retrieveUpdateFunctionForRecord(pvStruct &pvStruct) const
{
	
	if (pvStruct.pvRecord == "GETSETI")
	{
		pvStruct.updateFunction = this->updateCurrent;
	}
	if (pvStruct.pvRecord == "RPOWER")
	{
		pvStruct.updateFunction = this->updatePSUState;
	}
	if (pvStruct.pvRecord == "READI")
	{
		pvStruct.updateFunction = this->updateREADI;
	}
	if (pvStruct.pvRecord == "RILK")
	{
		pvStruct.updateFunction = this->updateRILK;
	}
}

```

## Source

## Test

## CMakeLists