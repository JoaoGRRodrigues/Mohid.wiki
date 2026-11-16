<!-- generated from docs/manual/overview/mohid-input-output.md by scripts/wiki_sync.py; do not edit here -->

# Mohid Input/Output

In MOHID, input and output is made via ASCII and [HDF5](Tools-Hdf5) files. ASCII files are handled by [Module EnterData](Base-Module-enterdata) and HDF5 files by [Module HDF5](Base-Module-hdf5). Both the ASCII files and HDF5 files have [specific format conventions for MOHID](Input-Output-Formats-Input-data-formats). These conventions were defined in order to reduce [input data errors](Input-Output-Input-data-errors) and standardize the output formats so that [Mohid Graphical User Interfaces](Tools-GUI-Mohid-graphical-user-interfaces) can use them straightforwardly.

## Input

To input data into MOHID please see [Module FillMatrix](Base-Module-fillmatrix) and [Module EnterData](Base-Module-enterdata).

## Output

### HDF outputs

- [OUTPUT\_TIME](Input-Output-Keywords-Output-time)
- [SURFACE\_OUTPUT\_TIME](Input-Output-Keywords-Surface-output-time)

### Time series outputs

[Module TimeSerie](Water-Modules-Timeserie)

