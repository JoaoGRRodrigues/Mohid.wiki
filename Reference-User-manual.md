<!-- generated from docs/manual/reference/user-manual.md by scripts/wiki_sync.py; do not edit here -->

# User manual

To use MohidReservoirOptimization you need to create a working environment consisting of:

- A working executable for your OS of choice;
- A file called '[nomfich.dat](Input-Output-Nomfich-dat-file)' containig the name of the input and output files used by this program;
- A [bathymetry](Input-Output-Formats-Bathymetry) file;
- A reservoir [acomulated volumes](Reference-Acomulated-volumes) file;
- The name of the resulting bathymetry file - note that if a file with the same name already exsts, it will be deleted.

To run MohidReservoirOptimization you must place in the executable's directory a text file named nomfich.dat. nomfich.dat must contain the following keywords:

- IN\_MODEL - path and file name of the [data file](Reference-Data-file);
- W2\_BATHYMETRY - bathymetry data file, it can either be in [free form](Reference-Free-form) or in [CQUAL-W2's format](Input-Output-Formats-Cqual-w2-s-format);
- W2\_BATHYMETRY\_MODIFIED - the resulting CQUAL-W2 bathymetry file;
- RESERVOIR\_DATA - path and file name of the file with [acomulated volumes](Reference-Acomulated-volumes);
- W2\_CONTROL\_FILE - path to CQUAL-W2's control file.

Sample nomfich.dat file:

---

IN\_MODEL  : ../../../barragens/W2/inic/Alqueva/ReservoirOptimization.Alqueva.dat
W2\_BATHYMETRY  : ../../../barragens/W2/inic/Alqueva/Bth\_Alqueva.npt
RESERVOIR\_DATA  : ../../../barragens/W2/inic/Alqueva/Fill\_Alqueva.txt
W2\_BATHYMETRY\_MODIFIED  : ../../../barragens/W2/modified/Alqueva/Bth\_Alqueva.Modified.npt
W2\_CONTROL\_FILE  : ../../../barragens/W2/inic/Alqueva/W2\_conAlqueva.npt

---

