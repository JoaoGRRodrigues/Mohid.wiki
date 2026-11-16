<!-- generated from docs/manual/water/README.md by scripts/wiki_sync.py; do not edit here -->

# MOHID Water

The three-dimensional hydrodynamic and water-quality model for estuaries, coastal seas and reservoirs.

## Sections

- [Modules](Water-Modules) (41 pages)

## Pages

- [Adsorption/Desorption](Water-Adsorption-desorption) — Adsorption relates to the process where a solute in a liquid phase becomes bonded to the surface of a solid (Linde, 2002). It can occur in three major…
- [Advection numerical scheme](Water-Advection-numerical-scheme) — 1 - First order upwind is the more robust but the less precise;
- [Atmospheric boundary condition](Water-Atmospheric-boundary-condition) — For each water property the user needs to define if it want or not to impose atmospheric fluxes. Here's an example of atmospheric properties that need…
- [Automatic Data Interpolation](Water-Automatic-data-interpolation) — A model is setup to run every week. However he will OBCs and initial conditions for u, v, S, T and waterlevel. Thus, the external data needs to be int…
- [Blumberg-Kantha radiation scheme](Water-Blumberg-kantha-radiation-scheme) — In order to activate the Blumberg-Kantha radiation scheme keyword
- [Bottom boundary condition](Water-Bottom-boundary-condition) — For each water property the user needs to define if it wants or not to impose sediment-water fluxes of particulate or dissolved matter. An example of…
- [Coupling Water-Atmosphere User Manual](Water-Coupling-water-atmosphere-user-manual) — This user manual intends to help MOHID users to construct properties in the atmospheric and interface water-air compartments, in a way that his modeli…
- [Diffusion values](Water-Diffusion-values) — By default the horizontal turbulent viscosity is assumed equal to the horizontal turbulent diffusion (or diffusivity). In the vertical, the same is as…
- [Energy](Water-Energy) — Kinetic energy
- [Evolution](Water-Evolution) — There are several ways of running MOHID water hydrodynamics. The keyword that controls these several ways is EVOLUTION from the module Hydrodynamic fi…
- [Hydrolight](Water-Hydrolight) — Hydrolight is a radiative transfer numerical model that solves the time - independent radiative transfer equation. In order to compute the radiance, H…
- [ImposedSolution](Water-Imposedsolution) — The idea behind the imposed solution, is the ability to load pre-calculated hydrodynamic and waterproperties values from hdf5 files. Typically is used…
- [Mercator Automatic Data Acquisition](Water-Mercator-automatic-data-acquisition) — This article describes the automatic data acquisition system built to get large-scale circulation model gridded data from Mercator-Océan ftp server. A…
- [Model setup methodology](Water-Model-setup-methodology)
- [Modeling waterproperties transport](Water-Modeling-waterproperties-transport) — Check the bathymetry:
- [Mohid Water](Water-Mohid-water) — MOHID Water consists of a three-dimensional numerical model to simulate surface water bodies such as rivers, reservoirs, estuaries, coastal areas or t…
- [Mohid Water Physics](Water-Mohid-water-physics) — Module Lagrangian
- [MPIConfig.dat](Water-Mpiconfig-dat) — The MPIConfig.dat file is no longer used in MPICH 1.2.x. You must write a command line with every option you intend to use.
- [Open Boundary conditions](Water-Open-boundary-conditions) — For each property it's possible to define a specific boundary condition. The available options are:
- [OpModel TimeLine](Water-Opmodel-timeline) — This article describes the Mercator-IST operational system timeline.
- [Point Origin](Water-Point-origin) — To define a point origin in the lagrangian module you need to define the coordinates where the tracers are to be released. This can be done in several…
- [Relaxation](Water-Relaxation) — Relaxation schemes are used in MOHID Water to relax computed solutions to a reference solution. The standard method follows the equation:

## Short entries

### Main

#### Overview

#### Sequence

##### Simple simulations

##### Parallel nested simulations

#### References

### Modelacao ambiental

#### Links exteriores

- [Página modelação ambiental IST](https://fenix.ist.utl.pt/homepage/ist146730/modelacao-ambiental-2007-2008)

### Mohid Base 1

MOHID Base 1 is a set of modules in [Mohid Framework](Development-Programming#mohid-framework#mohid-framework) that handle specific operations used by several numerical models and tools in MOHID Water Modelling System.

### Mohid Base 2

MOHID Base 2 is a set of modules in [Mohid Framework](Development-Programming#mohid-framework#mohid-framework) that manage gridded information in MOHID Water Modelling System.

