<!-- generated from docs/manual/water/modules/sediment.md by scripts/wiki_sync.py; do not edit here -->

# Module Sediment

## Overview

Module Sediment allows simulating the dynamics of sediments in natural systems under the action of waves and currents. It allows to assess the transport of multiple sediment fractions (non-cohesive and cohesive) and associated morphological evolution. The effects of mixed size fractions on sediment motion are taken into account.The bottom column can be divided into several layers to represent bottom stratigraphy. The consolidation of cohesive sediments can increase the bed density, affecting the resistance to erosion, the thickness of the sediment column and the bathymetry. As cohesive sediment form flocs, the diameter of individual particles becomes irrelevant for their transport. Therefore, cohesive sediment was assigned as a unique class, considering flocculation as a function of suspended sediment concentration and turbulence. In contrast, the number of sand classes is unlimited.

## Main options

In order to consider Module Sediment in [MOHID Water](Water-Mohid-water) simulations, the following keyword must be activated in the [Module Model](Water-Modules#module-model#module-model) input data file:

```
SEDIMENT : 1
```

The options of Module Sediment are defined in the input file ([Sediment.dat](Input-Output-Sediment-dat)).

The geometry of the sediment column is given in a different file ([SedimentGeometry.dat](Input-Output#sedimentgeometry-dat#sedimentgeometry-dat)).

Other modules must be modified: ([InterfaceSedimentWater.dat](Input-Output-Interfacesedimentwater-dat)) ([WaterProperties.dat](Input-Output-Waterproperties-dat)) ([Free Vertical Movement.dat](Input-Output-Free-vertical-movement-dat))

## References

- Franz, G., Leitão, P., Pinto, L., Jauch, E., Fernandes, L. and Neves, R., 2017. Development and validation of a morphological model for multiple sediment classes. International Journal of Sediment Research, 32(4), pp.585-596.
- Franz, G., Delpey, M.T., Brito, D., Pinto, L., Leitão, P. and Neves, R., 2017. Modelling of sediment transport and morphological evolution under the combined action of waves and currents. Ocean Science, 13(5), p.673.

