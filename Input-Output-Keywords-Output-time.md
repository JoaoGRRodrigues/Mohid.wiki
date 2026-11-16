<!-- generated from docs/manual/io/keywords/output-time.md by scripts/wiki_sync.py; do not edit here -->

# OUTPUT TIME

## Overview

OUTPUT\_TIME is a [keyword](Input-Output-Keywords-Keywords) which is common to several MOHID [modules](Water-Modules-Modules). It is normally used to identify the frequency of results outputs in [HDF5](Tools-Hdf5) format.

## Usage

This keyword enables to read an array of numbers which specify the output times and frequency. The first number represents the time (in seconds) after the beginning of the simulation in which the first output will be written. The following numbers represent the second, third, fourth...(and so on) times (in seconds) after the beginning of the simulation in which the second, third, fourth...(and so on) outputs will be written. The last number represents the time step (in seconds) with which the following outputs will be made.

## Sample

This example will produce outputs in the initial instant of the simulation and afterwards with a time step of 3600 seconds.

```
OUTPUT_TIME      : 0.  3600.
```

This example will produce an output in the initial instant of the simulation, a second output 21600 seconds after the beginning of the simulation, a third 86400 seconds after the beginning of the simulation and afterwards with a time step of 3600 seconds.

```
OUTPUT_TIME      : 0.  21600. 86400. 3600.
```

## Other information

Here is a list of modules in which this keyword can be used in the correspondent data files:

- [Module Hydrodynamic](Water-Modules-Hydrodynamic)
- [Module WaterProperties](Water-Modules-Waterproperties)
- [Module Turbulence](Water-Modules-Turbulence)
- [Module Lagrangian](Water-Modules-Lagrangian)
- [Module Assimilation](Water-Modules-Assimilation)
- [Module InterfaceWaterAir](Water-Modules-Interfacewaterair)
- [Module InterfaceSedimentWater](Water-Modules-Interfacesedimentwater)
- [Module Atmosphere](Water-Modules-Atmosphere)
- [Module SedimentProperties](Water-Modules-Sedimentproperties)
- [Module Consolidation](Water-Modules-Consolidation)
- [Module Waves](Water-Modules-Waves)
- [Module Sand](Water-Modules-Sand)

## See also

[SURFACE\_OUTPUT\_TIME](Input-Output-Keywords-Surface-output-time)

