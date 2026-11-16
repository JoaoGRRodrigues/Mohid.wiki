<!-- generated from docs/manual/tools/gui/mohid-graphical-user-interfaces.md by scripts/wiki_sync.py; do not edit here -->

# Mohid Graphical User Interfaces

The graphical user interfaces of the MOHID Water Modeling System are a set of programs to pre and post process the input and output data needed by the different numerical programs. This chapter describes how the user interfaces integrated in the MOHID Water Modeling System work and how they interact with the numerical code.

The core graphical user interfaces are:

- [Mohid GUI](Tools-GUI-Mohid-gui) - a graphical user interface to handle file structure organization of all files which are needed to set up a MOHID numerical simulation;
- [Mohid GIS](Tools-GUI-Mohid-gis) - a geographical information system which handles spatial and temporal variable data required or produced by MOHID numerical programs;
- [Mohid PostProcessor](Tools-GUI-Mohid-postprocessor) - a graphical user interface which displays data stored in HDF files as animation on the screen;
- [Mohid Time Series Editor](Tools-GUI-Mohid-time-series-editor) – a graphical user interface which allows the user to visualize in a quick way time series data required or produced by MOHID numerical programs.
- [Mohid Statistics Analyser](Tools-GUI-Mohid-statistics-analyser) - an application to perform statistical analysis of [time series](Input-Output-Formats-Time-series).

Data exchange between MOHID Graphical User Interfaces and MOHID numerical programs is done by files. There are two types of files which are used: (i) ASCII text files which follow a proper formatting and [HDF files](Input-Output-Formats-Hdf-file). See also [Input Data Formats](Input-Output-Formats-Input-data-formats).

