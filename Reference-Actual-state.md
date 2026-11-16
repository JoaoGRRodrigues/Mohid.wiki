<!-- generated from docs/manual/reference/actual-state.md by scripts/wiki_sync.py; do not edit here -->

# Actual state

Mohid Water Modelling System is organized in a hierarchical modular structure being, at the present time, constituted by over 60 [modules](Water-Modules-Modules) which complete around 300000 source code lines. Each module is responsible to manage a certain kind of information handling a specific function or process. The information flux between modules is made in a client/server basis, assuring the information encapsulation in each module. Each module manages his associated memory, which is dynamically allocated.

In order to convert, programmatically, environmental systems into a numerical model, an analysis of processes included in the model and the environmental compartments in which they take place, had to be conducted. Environmental systems are assumed to be divided into three compartments or media: air, water and land. This was the approach followed to reach the actual structure of Mohid leading to six functional groups of modules:

> -   **Global parameters modules** – modules which handle global parameters like recognized property lists, time handling and functions, etc (e.g. [Module GlobalData](Base-Module-globaldata), [Module Time](Water-Modules#module-time#module-time));
> -   **Independent functions modules** – modules that handle specific operations (e.g. [Module Functions](Base-Module-functions) – various mathematical or scientific functions, Module Triangulation – performs advanced triangulation, Module LUD – equations systems solver);
> -   **Structural modules** - modules that handle geometry domain discretization, transformation and referentials, using variables like distances, areas, volumes, compute points, etc. (e.g. [Module HorizontalGrid](Water-Modules#module-horizontalgrid#module-horizontalgrid) – handles the horizontal discretization, [Module HorizontalMap](Base-Module-horizontalmap) – handles 2D horizontal mapping of grid cells like covered and uncovered cells, [Module Map](Base-Module-map) – handles 3D mapping of grid cells, [Module Geometry](Base-Module-geometry) - handles the vertical discretization and volumes);
> -   **Data handling modules** – modules that perform I/O operations (e.g. [Module EnterData](Base-Module-enterdata) – reads and writes ASCII data files, [Module HDF5](Base-Module-hdf5) – reads and writes matricial data into HDF5 format, [Module TimeSerie](Water-Modules-Timeserie) – reads and writes formatted time series ASCII files);
> -   **Specific functions modules** – modules that perform specific operations that can only be used in MOHID (e.g. [Module BoxDif](Base-Module-boxdif) - divides 2D and 3D domains into boxes and computes exchanges between boxes, total mass inside a box or process rates within a box, [Module Statistics](Water-Modules-Statistics) - computes basic statistic operations over space and time, [Module Interface](Base-Module-interface) - interface between 3D and 0D models, [Module WaterQuality](Water-Modules-Waterquality) – pelagic biochemical module);
> -   **Processes modules** - modules that correspond to the different processes taking place in the different environmental compartments ([Module Hydrodynamic](Water-Modules-Hydrodynamic), [Module WaterProperties](Water-Modules-Waterproperties), [Module Turbulence](Water-Modules-Turbulence), [Module Lagrangian](Water-Modules-Lagrangian), [Module InterfaceSedimentWater](Water-Modules-Interfacesedimentwater), [Module InterfaceWaterAir](Water-Modules-Interfacewaterair), [Module Atmosphere](Water-Modules-Atmosphere));

All programs included in MOHID Water Modelling System are built on the top of one or more base libraries and the three core executables files can be found at the top of the pyramid:

> -   [MOHID Water](Water-Mohid-water) - Three-dimensional numerical program to simulate surface water bodies.
> -   [MOHID Land](Land-Mohid-land) - Watershed model. Numerical program to simulate hydrographic basin and aquifers;

Smaller utility programs are easily built on the top of the libraries, which are usually designed for pre or post-processing results of the models. This support tools are normally managed by graphical user interfaces which allow management of input data, control of program execution, and output results analysis, along with other pre- and post-processsing operations.

The integration of MOHID’s different tools can be easily achieved since these tools are based on the same framework. This coupling can thus be used to study the water cycle and its associated processes in an integrated approach.

