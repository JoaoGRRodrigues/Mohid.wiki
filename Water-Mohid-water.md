<!-- generated from docs/manual/water/mohid-water.md by scripts/wiki_sync.py; do not edit here -->

# Mohid Water

## Overview

MOHID Water consists of a three-dimensional numerical model to simulate surface water bodies such as rivers, reservoirs, estuaries, coastal areas or the ocean. It is one of the main programs in [MOHID Water Modelling System](Overview#mohid-water-modelling-system#mohid-water-modelling-system), written in FORTRAN 95 using an [object oriented programming](Development-Programming-Object-oriented-programming-in-mohid) phylosophy. It is composed of a series of [modules](Water-Modules-Modules) built on top of [Mohid Base 1](Water#mohid-base-1#mohid-base-1) and [Mohid Base 2](Water#mohid-base-2#mohid-base-2). These modules are mainly responsible for computing physical or biogeochemical process, e.g. [Module Hydrodynamic](Water-Modules-Hydrodynamic), [Module WaterProperties](Water-Modules-Waterproperties), [Module Turbulence](Water-Modules-Turbulence), [Module Lagrangian](Water-Modules-Lagrangian), etc.

MOHID Water was designed in order to be able to simulate aquatic systems dividing them into three compartments or media: air, water and land. Thus it was constructed assuming: one model consisting of two main interfaces: the water-sediment interface and the water-air interface, dividing three well defined compartments, the atmosphere, the water column and the sediment. The two interfaces should be able to communicate by handling the fluxes between the three compartments. To do this, two modules were created: [Module InterfaceSedimentWater](Water-Modules-Interfacesedimentwater) and [Module InterfaceWaterAir](Water-Modules-Interfacewaterair).

Thus, the model was set up in a way that each of the three compartments did not have access to another compartment, being all communications made by the interface modules. That is, with this organization, [Module SedimentProperties](Water-Modules-Sedimentproperties) and [Module Consolidation](Water-Modules-Consolidation) (representative of the sediment column), communicate only with [Module InterfaceSedimentWater](Water-Modules-Interfacesedimentwater), as well as modules Hydrodynamic, WaterProperties, Turbulence and Lagrangian (representative of the water column). These modules also communicate with [Module InterfaceWaterAir](Water-Modules-Interfacewaterair) which provides the connection with [Module Atmosphere](Water-Modules-Atmosphere). [Module Model](Water-Modules#module-model#module-model) controls and manages all the information fluxes.

## Physics

[Mohid Water Physics](Water-Mohid-water-physics)

## Biogeochemistry

[Mohid Water Biogeochemistry](Overview#mohid-water-biogeochemistry#mohid-water-biogeochemistry)

[Heavy metals](Reference-Heavy-metals)

## Sediments

[Module Sediment](Water-Modules-Sediment)

## Other features

[Parallel processing](Development-Programming-Parallel-processing)

## Support Tools

[Mohid Water support tools](Tools-Mohid-support-tools)

## Others

[Mohid Water software](Reference-Mohidwater)

[Modeling the water properties transport - a step by step methodology](Water-Modeling-waterproperties-transport)

[Relaxation](Water-Relaxation) - using [Module Assimilation](Water-Modules-Assimilation)

[Nesting models](Reference-Nesting-models)

[New: MOHID Water Vectorial and Angle Properties](Reference-New-mohid-water-vectorial-and-angle-properties)

