<!-- generated from docs/manual/water/modules/README.md by scripts/wiki_sync.py; do not edit here -->

# Modules

Optional physical, biogeochemical and numerical modules that extend the base model.

## Pages

- [Module Assimilation](Water-Modules-Assimilation) — Reads the reference and relaxation-coefficient fields used by the relaxation schemes.
- [Module Atmosphere](Water-Modules-Atmosphere) — Meteorological data for the processes at the water-air interface, such as wind shear stress and heat fluxes.
- [Module Benthos](Water-Modules-Benthos) — Zero-dimensional biogeochemical model of the main benthic processes: algae mortality, organic-matter mineralisation, biogenic silica dissolution and oxygen depletion.
- [Module CEQUALW2](Water-Modules-Cequalw2) — CE-QUAL-W2 ecological formulations re-programmed in MOHID for 3D applications.
- [Module Consolidation](Water-Modules-Consolidation) — Computes the sediment column geometry, accounting for consolidation and erosion, and the associated dry sediment and interstitial water volumes.
- [Module Discharges](Water-Modules-Discharges) — Handles all point discharges, including their property concentrations and momentum.
- [Module DrainageNetwork](Water-Modules-Drainagenetwork) — Drainage network module shared by MOHID Land and MOHID River Network.
- [Module FreeVerticalMovement](Water-Modules-Freeverticalmovement) — Computes vertical fluxes of particulate water properties, normally the settling velocity.
- [Module GOTM](Water-Modules-Gotm) — Wrapper for the GOTM turbulence routines coupled into MOHID in 2001.
- [Module Hydrodynamic](Water-Modules-Hydrodynamic) — Solves the primitive continuity and momentum equations for surface elevation and the 3D velocity field.
- [Module HydrodynamicFile](Water-Modules-Hydrodynamicfile) — Auxiliary module that integrates the hydrodynamic solution in space and time and stores it in a file.
- [Module InterfaceSedimentWater](Water-Modules-Interfacesedimentwater) — Computes boundary conditions at the bottom of the water column and fluxes at the water-sediment interface.
- [Module InterfaceWaterAir](Water-Modules-Interfacewaterair) — Computes processes at the water-air interface, such as wind shear stress, radiation balance and heat fluxes.
- [Module Jet](Water-Modules-Jet) — MOHIDJET integral model, used to simulate the initial dilution of outfall jets.
- [Module Lagrangian](Water-Modules-Lagrangian) — Lagrangian transport model for localised processes with sharp gradients, such as outfalls and dredging plumes.
- [Module LagrangianGlobal](Water-Modules-Lagrangianglobal) — Deep upgrade of the Lagrangian module that runs a single model across nested grids.
- [Module Life](Water-Modules-Life) — Multiparameter biogeochemical module based on ERSEM.
- [Module MacroAlgae](Water-Modules-Macroalgae) — Zero-dimensional biogeochemical model for attached and drifting macroalgae.
- [ModuleNETCDF](Water-Modules-Modulenetcdf) — Interface module between the netcdf libraries and the Mohid Framework.
- [Module dependency diagrams](Water-Modules-Modules) — Dependency diagrams of the modules in each MOHID project.
- [Module Oil](Water-Modules-Oil) — Predicts the trajectory and weathering of oil spills.
- [Module Reservoirs](Water-Modules-Reservoirs) — Computes reservoir dynamics that change river flows and concentrations.
- [Module Sand](Water-Modules-Sand) — Bed-load sand transport module developed from Hidromod engineering projects.
- [Module Sediment](Water-Modules-Sediment) — Simulates sediment dynamics under waves and currents, including multiple sediment fractions and morphological evolution.
- [Module SedimentProperties](Water-Modules-Sedimentproperties) — Handles the sediment compartment: a saturated porous medium of sediments and interstitial water.
- [Module SedimentQuality](Water-Modules-Sedimentquality) — Zero-dimensional module for the sediment biological processes carried out by bacteria.
- [Module Statistics](Water-Modules-Statistics) — Calculates time statistics such as averages, standard deviations, maxima and minima.
- [Module TimeSerie](Water-Modules-Timeserie) — Manages Time Series files, both input and output.
- [Module Turbine](Water-Modules-Turbine) — Calculates the force exerted by turbines on the flow and the power and energy extracted.
- [Module Turbulence](Water-Modules-Turbulence) — Horizontal and vertical turbulence closure options, including the GOTM library.
- [W2 con sample](Water-Modules-W2-con-sample) — Keywords of a `w2_con.npt` file that must be changed from the Beliche reference run.
- [Module WaterProperties](Water-Modules-Waterproperties) — 3D Eulerian transport module that computes the evolution of properties in the water column.
- [Module WaterQuality](Water-Modules-Waterquality) — Ecological model adapted from EPA (1985), covering the nitrogen, oxygen, phosphorus and silica cycles.
- [Module Waves](Water-Modules-Waves) — Simulates surface waves, either as a wave database or through a wave generation model.

