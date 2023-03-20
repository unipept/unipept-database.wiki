This page lists all the different files (and file formats) that are being used by the different steps in the database construction process of Unipept's database.

# NCBI
The files in this section are all provided by NCBI and can be retrieved from their FTP-server: [https://ftp.ncbi.nih.gov/pub/taxonomy/taxdmp.zip](https://ftp.ncbi.nih.gov/pub/taxonomy/taxdmp.zip).
The ZIP-file linked above contains more files than the ones listed below, but these are not of interested to our project.

## names.dmp
This file contains all NCBI taxa and their associated name.

### Example
```
1	|	all	|		|	synonym	|
1	|	root	|		|	scientific name	|
2	|	Bacteria	|	Bacteria <bacteria>	|	scientific name	|
```

## nodes.dmp
This file contains all NCBI taxa and the associated ranks and lineage (as described by the NCBI taxonomy).

### Example
```
1	|	1	|	no rank	|		|	8	|	0	|	1	|	0	|	0	|	0	|	0	|	0|		|
2	|	131567	|	superkingdom	|		|	0	|	0	|	11	|	0	|	0	|	0	|	0	|0	|		|
```

# EC
The files in this section are provided by the Enzyme Commission and can be retrieved from the Expasy FTP-server:
[https://ftp.expasy.org/databases/enzyme/enzclass.txt](https://ftp.expasy.org/databases/enzyme/enzclass.txt).

## enzclass.txt
This file contains all EC-numbers and their associated name.

### Example
```
----------------------------------------------------------------------------
        ENZYME nomenclature database
        SIB Swiss Institute of Bioinformatics; Geneva, Switzerland
----------------------------------------------------------------------------

Description: Definition of enzyme classes, subclasses and sub-subclasses
Name:        enzclass.txt
Release:     22-Feb-2023

----------------------------------------------------------------------------

1. -. -.-  Oxidoreductases.
1. 1. -.-   Acting on the CH-OH group of donors.
1. 1. 1.-    With NAD(+) or NADP(+) as acceptor.
1. 1. 2.-    With a cytochrome as acceptor.
1. 1. 3.-    With oxygen as acceptor.
1. 1. 4.-    With a disulfide as acceptor.
```