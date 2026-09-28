This page lists the sources `pipelines/suffix-array/build.sh` downloads, and the files it reads
from them. What it makes of them is described in [Final output files](Final-output-files).

| Source | Downloaded from | Variable to read it from elsewhere |
| --- | --- | --- |
| UniProtKB Swiss-Prot | `https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.dat.gz` | `UNIPEPT_SWISSPROT_URL` |
| UniProtKB TrEMBL | `https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_trembl.dat.gz` | `UNIPEPT_TREMBL_URL` |
| the UniProtKB release | `https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/RELEASE.metalink` | `UNIPEPT_RELEASE_METALINK_URL` |
| NCBI taxonomy | see [NCBI](#ncbi) | `UNIPEPT_TAXDMP_URL` |
| EC classes | `https://ftp.expasy.org/databases/enzyme/enzclass.txt` | `UNIPEPT_EC_CLASS_URL` |
| EC numbers | `https://ftp.expasy.org/databases/enzyme/enzyme.dat` | `UNIPEPT_EC_NUMBER_URL` |
| GO terms | `http://geneontology.org/ontology/go-basic.obo` | `UNIPEPT_GO_TERM_URL` |
| InterPro entries | `http://ftp.ebi.ac.uk/pub/databases/interpro/current_release/entry.list` | `UNIPEPT_INTERPRO_URL` |
| UniProt reference proteomes | `https://rest.uniprot.org/proteomes/stream?fields=upid,organism_id,protein_count&format=tsv&query=reference:true` | `UNIPEPT_REFERENCE_PROTEOME_URL` |

The release metalink is where the build reads which UniProtKB release it is building, written to
`.version` as `YYYY.MM`.

## Reading a source from elsewhere

Every source can be read from a mirror or a local file instead, by setting its variable before the
build; a `file://` URL works. The variables and the defaults they replace are in
[`pipelines/lib/sources.sh`](https://github.com/unipept/unipept-database/blob/master/pipelines/lib/sources.sh).
For a build through `.deploy/build.sh`, export them in the environment it runs in, or in the
host's `deploy.conf` as `export UNIPEPT_SWISSPROT_URL=...`: the pipeline runs as a process of its
own, and only sees variables that are exported.

# NCBI
The taxonomy comes from NCBI's taxonomy dump, a ZIP file of which only the two files below are read.
The build takes the `taxdmp_v2.zip` attached to the latest release of this repository when there is
one, and otherwise NCBI's own,
[https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdmp.zip](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdmp.zip).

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
[https://ftp.expasy.org/databases/enzyme](https://ftp.expasy.org/databases/enzyme).

## enzclass.txt
Available at [https://ftp.expasy.org/databases/enzyme/enzclass.txt](https://ftp.expasy.org/databases/enzyme/enzclass.txt).
This file contains the EC-numbers (and their associated names) on the `class`, `subclass` and `subsubclass` level.
The information about EC-numbers on the deepest level is available in the [`enzyme.dat`](#enzymedat] file.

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

## enzyme.dat
This file is available at [https://ftp.expasy.org/databases/enzyme/enzyme.dat](https://ftp.expasy.org/databases/enzyme/enzyme.dat) and it contains all EC-numbers on the deepest level of the EC ontology (including their name).

### Example
```
CC   -----------------------------------------------------------------------
CC
CC   ENZYME nomenclature database
CC
CC   -----------------------------------------------------------------------
CC   Release of 22-Feb-2023
CC   -----------------------------------------------------------------------
CC
CC   Alan Bridge and Kristian Axelsen
CC   SIB Swiss Institute of Bioinformatics
CC   Centre Medical Universitaire (CMU)
CC   1, rue Michel Servet
CC   1211 Geneva 4
CC   Switzerland
CC
CC   Email: enzyme@expasy.org
CC
CC   WWW server: http://enzyme.expasy.org/
CC
CC   -----------------------------------------------------------------------
CC   Copyrighted by the SIB Swiss Institute of Bioinformatics and
CC   distributed under the Creative Commons Attribution (CC BY 4.0) License
CC   -----------------------------------------------------------------------
//
ID   1.1.1.1
DE   alcohol dehydrogenase.
AN   aldehyde reductase.
CA   (1) a primary alcohol + NAD(+) = an aldehyde + H(+) + NADH.
CA   (2) a secondary alcohol + NAD(+) = a ketone + H(+) + NADH.
CC   -!- Acts on primary or secondary alcohols or hemi-acetals with very broad
CC       specificity; however the enzyme oxidizes methanol much more poorly
CC       than ethanol.
CC   -!- The animal, but not the yeast, enzyme acts also on cyclic secondary
CC       alcohols.
DR   P07327, ADH1A_HUMAN;  P28469, ADH1A_MACMU;  Q5RBP7, ADH1A_PONAB;
DR   P25405, ADH1A_SAAHA;  P25406, ADH1B_SAAHA;  P00327, ADH1E_HORSE;
DR   P00326, ADH1G_HUMAN;  O97959, ADH1G_PAPHA;  P00328, ADH1S_HORSE;
DR   P80222, ADH1_ALLMI ;  P30350, ADH1_ANAPL ;  P49645, ADH1_APTAU ;
DR   P06525, ADH1_ARATH ;  P41747, ADH1_ASPFN ;  Q17334, ADH1_CAEEL ;
DR   P43067, ADH1_CANAX ;  P85440, ADH1_CATRO ;  P14219, ADH1_CENAM ;
```