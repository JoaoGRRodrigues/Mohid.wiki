<!-- generated from docs/manual/water/energy.md by scripts/wiki_sync.py; do not edit here -->

# Energy

**Energy** calculates a domain averaged timeseries of the following diagnostic properties:

Kinetic energy 

is the mass with squared velocity modulus product integration.

Potential energy 

is the mass with gravitic constant and hydrographic zero distance product integration.

Enstrophy 

Is the squared velocity curl integral.

Volume 

is the integral of all wet [T-cells](Base-Module-geometry) volumes.

Mass 

is the density with [T-cells](Base-Module-geometry) volume product integration.

The diagnostic properties computation can be found in the routine **ComputeSystemEnergy** inside the [Module Hydrodynamic](Water-Modules-Hydrodynamic). All the properties were interpolated to type [T-Cells](Base-Module-geometry).

## Usage

```
Energy: 1
```

## See also

- [Module Hydrodynamic](Water-Modules-Hydrodynamic)

