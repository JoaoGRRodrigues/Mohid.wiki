<!-- generated from docs/manual/water/modules/README.md by scripts/wiki_sync.py; do not edit here -->

# Modules

Optional physical, biogeochemical and numerical modules that extend the base model.

## Pages

- [Module Assimilation](Water-Modules-Assimilation) — Module Assimilation is responsible for handling information used in relaxation schemes. It mainly reads the reference fields and the relaxation coeffi…
- [Module Atmosphere](Water-Modules-Atmosphere) — The atmosphere module is responsible for meteorological data needed to compute processes occurring at the water-air interface, such as computing wind…
- [Module Benthos](Water-Modules-Benthos) — Module Benthos is a zero-dimensional biogeochemical model and was designed to compute, using simple model formulations, some of the main benthic bioge…
- [Module CEQUALW2](Water-Modules-Cequalw2) — Module CEQUALW2 is a module using the CE-QUAL-W2 ecological model formulations. CE-QUAL-W2 is 2D laterally average hydrodynamic and ecological model d…
- [Module Consolidation](Water-Modules-Consolidation) — The sediment compartment is constituted by a module which computes the sediment geometry (variations due to erosion and consolidation), namely dry sed…
- [Module Discharges](Water-Modules-Discharges) — Module Discharges handles all the point discharges in Mohid Water Modelling System. These discharges can be simple water discharges but can also have…
- [Module DrainageNetwork](Water-Modules-Drainagenetwork) — This module can be used by two models: MOHID Land, and MOHID River Network. Like other modules, it has a specific input file, called DrainageNetwork\X…
- [Module FreeVerticalMovement](Water-Modules-Freeverticalmovement) — The free vertical movement module computes particulate water properties vertical fluxes. It is normally used to computed settling velocity in cohesive…
- [Module GOTM](Water-Modules-Gotm) — Module GOTM is a "wrap-up" module containing GOTM routines which were coupled into MOHID in 2001. This routines consist of a set of turbulence models…
- [Module Hydrodynamic](Water-Modules-Hydrodynamic) — The hydrodynamic model solves the primitive continuity and momentum equations for the surface elevation and 3D velocity field for incompressible flows…
- [Module HydrodynamicFile](Water-Modules-Hydrodynamicfile) — Module HydrodynamicFile can be seen as an auxiliary module, which allows the user to integrate the hydrodynamic solution in space and in time and stor…
- [Module InterfaceSedimentWater](Water-Modules-Interfacesedimentwater) — The sediment-water interface module computes boundary conditions at the bottom of the water column. It computes shear stress as a boundary condition t…
- [Module InterfaceWaterAir](Water-Modules-Interfacewaterair) — The water-air interface module is responsible by processes occurring at the water-air interface, such as computing wind shear stress, radiation balanc…
- [Module Jet](Water-Modules-Jet) — Module JET, also known as MOHIDJET integral model, aims to simulate the initial dilution associated to outfalls jets. The model is used as an initial…
- [Module Lagrangian](Water-Modules-Lagrangian) — Lagrangian transport models are very useful to simulate localized processes with sharp gradients (submarine outfalls, sediment erosion due to dredging…
- [Module LagrangianGlobal](Water-Modules-Lagrangianglobal) — The LangrangianGlobal Module is a deep upgrade of the Lagrangian Module. These upgrade has three main goals:
- [Module Life](Water-Modules-Life) — Module Life is a multiparameter biogeochemical module based on ERSEM. This is a more complex model compared to Module WaterQuality, which is able to s…
- [Module MacroAlgae](Water-Modules-Macroalgae) — Module MacroAlgae is a zero-dimensional biogeochemical model and was designed to compute the main biogeochemical processes related with macroalgae in…
- [Module Oil](Water-Modules-Oil) — The prediction and simulation of the trajectory and weathering of oil spills are essential to the development of pollution response and contingency pl…
- [Module Reservoirs](Water-Modules-Reservoirs) — Module Reservoirs allows to compute reservois dynamic that change river flows and concentrations. Module Reservoirs recieves flows and concentrations…
- [Module Sand](Water-Modules-Sand) — Module Sand was the result of the accumulated experience gain by Hidromod in the framework of many engineering projects [
- [Module Sediment](Water-Modules-Sediment) — Module Sediment allows simulating the dynamics of sediments in natural systems under the action of waves and currents. It allows to assess the transpo…
- [Module SedimentProperties](Water-Modules-Sedimentproperties) — Module SedimentProperties is responsible by handling the sediment compartment. The sediment column consists of a saturated porous media, formed by sed…
- [Module SedimentQuality](Water-Modules-Sedimentquality) — This is the 0D module that handles sediment biological processes made by bacteria as organic matter mineralization, nitrification, denitrification and…
- [Module Statistics](Water-Modules-Statistics) — It is better described in the support tool HDF5Statistics, but can be used in the MohidWater program.
- [Module TimeSerie](Water-Modules-Timeserie) — Module TimeSerie manages all operations involving Time Series files, namely in terms of input and output.
- [Module Turbine](Water-Modules-Turbine) — Module Turbine is in charge of calculating the force exerted by turbines in the water flow as well as the power and energy extraction. This implementa…
- [Module Turbulence](Water-Modules-Turbulence) — Burchard et al, 1999 – (http://www.gotm.net), a turbulence models library coupled with MOHID, including a k-ε model and Mellor-Yamada second order tur…
- [Module WaterProperties](Water-Modules-Waterproperties) — Module WaterProperties is the 3D eulerian transport module included in MOHID. Module WaterProperties is responsible for computing the properties evolu…
- [Module WaterQuality](Water-Modules-Waterquality) — Water Quality diagram that illustrates the document intitled MOHID WaterQuality Module - Technical Guide - September 2005.
- [Module Waves](Water-Modules-Waves) — Module Waves is responsible to simulate surface waves in MOHID. It can act as a wave database, reading wave data from files, or it can predict wave pa…
- [ModuleNETCDF](Water-Modules-Modulenetcdf) — ModuleNETCDF is an interface module between the netcdf libraries and Mohid Framework, and it was developed in order to read and write netcdf files in…
- [Modules](Water-Modules-Modules)

## Short entries

### Module AdvectionDiffusion

#### Overview

#### Advection

##### First order upwind

##### Second order upwind

##### Third order upwind

##### Total Variation Diminishing (TVD)

##### Central differences

#### Diffusion

#### Other remarks

### Module Bivalve

For more information please download the Module Bivalve Manual 

$$
[Download](http://www.mohid.com/PublicData/Products/Manuals/MOHID_Module_Bivalve_Manual.pdf)
$$

### Module GridData

Module GridData handles all information regarding reading and loading [Grid Data](Input-Output-Formats-Grid-data) files in MOHID, including [Bathymetry](Input-Output-Formats-Bathymetry) or Topography files.

### Module HorizontalGrid

#### Overview

Module HorizontalGrid manages all the information in MOHID regarding the horizontal discretization of a simulation domain. This information is read from a [grid](Input-Output-Formats-Grid) file.

#### Types of coordinates supported

##### Geographic

##### UTM

##### Portuguese Military

##### Simple geographic

##### Non-referenced

##### Circular

##### Netherlands RD

#### Coordinates conversion

#### References

### Module Model

#### Overview

Module Model handles all the information of a single model (in [Mohid Water](Water-Mohid-water)). It is responsible for constructing, modifying and destructing each model and for controlling information fluxes between the different modules, and time and mapping evolution.

#### See also

[Choose the model time step](Reference#choose-the-model-time-step#choose-the-model-time-step)

#### References

### Module Shell

Module Shell is the shell of a standard Mohid module, consisting of an almost empty module, which contains only module management code, used to fulfill the object oriented philosophy in which [Mohid Framework](Development-Programming#mohid-framework#mohid-framework) is based.

### Module Time

#### Overview

Module Time handles the time functions in MOHID.

#### See also

[MOHID Time format](Input-Output-Formats#mohid-time-format#mohid-time-format)

### Module TurbGOTM

#### Overview

Module TurbGOTM is an interface module used to wrap [Module GOTM](Water-Modules-Gotm) and couple it to [Module Turbulence](Water-Modules-Turbulence). As [GOTM](http://www.gotm.net) original code is programmed using a different philosophy than MOHID's, this module was designed in order to communicate with [Module Turbulence](Water-Modules-Turbulence) in a "MOHID compliant way".

