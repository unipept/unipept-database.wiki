Welcome to the Unipept Database wiki.
This repository contains all code that orchestrates the construction and structure of the Unipept Database, a peptide-centric database derived from the UniProtKB-resource which ultimately powers the Unipept metaproteomics analysis platform (see https://unipept.ugent.be).

# Database construction
The construction of the Unipept Database is performed by invoking the `build_database.sh` script.
This script resides in the `scripts` folder of this repository and can be started from the command line on a server, on your local machine or in a Docker container.
Example implementations for such a Docker container can be found in [this repository](https://github.com/unipept/docker-images).

On completion, the `build_database.sh` script will produce a list of compressed TSV-files that contain all data that subsequently needs to be fed into a relational database management system (such as MySQL or PostgreSQL).
All information on this wiki serves as an extensive reference for the output format of each of these files, and how the database construction process works internally.

## File formats
The construction process for the Unipept Database requires and produces a lot of different files that can be categorized in two different categories:

* [Final output files](final-output-files)
* [Intermediary files](intermediary-files)
* [Input files](input-files)
* [Unipept Database Index](unipept-database-index)

## Helper scripts
Since `build_database.sh` is a shell-script that has a very complex task to adhere to, we have developed a list of helper scripts (either written in Java or JavaScript) that are invoked by the main script and that each have a very specific function.
Below you can find a list of all of the helper scripts (that reside in the `scripts/helper_scripts` folder) and what input they require and what output they produce.

* [LineagesSequencesTaxons2LCAs.jar](lineages-sequences-taxons-2-lcas-jar)
* [NamesNodes2TaxonsLineages.jar](names-nodes-2-taxons-lineages-jar)
* [TaxonsUniprots2Tables.jar](taxons-uniprots-2-tables-jar)
* [XmlToTabConverter.jar](xml-to-tab-converter-jar)
* [FunctionalAnalysisPeptides.js](functional-analysis-peptides-js)
* [TaxaByChunk.js](taxa-by-chunk-js)
* [WriteToChunk.js](write-to-chunk-js)
* [filter_taxa.sh](filter-taxa-sh)

## Overview of `build_database.sh`
The most important script in this repository, `build_database.sh` which orchestrates the complete database construction process, consists of a series of complex steps which are all described in detail below.

### Variables

#### Sources
* `DB_TYPES`: An array containing all database types that should be processed by this script.
* `DB_SOURCES`: An array containing all database URLs that should be processed by this script. The $i$'th URL in this array should correspond with the $i$'th database type provided in the `DB_TYPES` array.

#### Tryptic digest
* `PEPTIDE_MIN_LENGTH`: The minimum length (inclusive) for tryptic peptides.
* `PEPTIDE_MAX_LENGTH`: The maximum length (inclusive) for tryptic peptides.

#### File storage locations
* `OUTPUT_DIR`: Folder in which the final TSV-files should be stored.
* `INTDIR`: Folder in which intermediate TSV-files should be stored (these are large, will be written once and read multiple times).
* `TEMP_DIR`: Folder in which temporary files, required by this script, can be stored.

#### System and memory configuration
* `JAVA_MEM`: How much memory is one Java-process allowed to use at the same time? Note that up to two Java-processes can be executed simultaneously.
* `CMD_SORT`: The particular Unix `sort` command that should be used (including relevant options).
* `CMD_GZIP`: The particular pipe compression command that should be used (including relevant options).
* `ENTREZ_BATCH_SIZE`: The size of requests that should be used to communicate with Entrez.

#### Resources
* `TAXON_URL`: URL of a NCBI taxon dump that adheres to the file format described [here](input-files#ncbi).
* `EC_CLASS_URL`: URL of a file with a listing of EC-numbers on the `class`, `subclass` and `subsubclass` level (including their associated name). Must adhere to the file format described [here](input-files#enzclasstxt).
* `EC_NUMBER_URL`: URL of a file with a listing of EC-numbers on the deepest level of the ontology. Must adhere to the file format described [here](input-files#enzymedat).
* `GO_TERM_URL`: URL of a file with all GO-terms.
* `INTERPRO_URL`: URL of a file with all InterPro-entries. 

### Functions

#### `create_taxon_tables`
##### Input files
* [`taxdmp.zip`](input-files#ncbi)
  * [`names.dmp`](input-files#namesdmp)
  * [`nodes.dmp`](input-files#nodesdmp)

##### Helper scripts
None

##### Implementation
Downloads a dump containing all NCBI taxa identifiers (including associated names and ranks) and converts these to two final output tables ([`taxons.tsv.gz`](final-output-files#taxonstsvgz) and [`lineages.tsv.gz`](final-output-files#lineagestsvgz)).

##### Output
* [`taxons.tsv.gz`](final-output-files#taxonstsvgz) (final output file)
* [`lineages.tsv.gz`](final-output-files#lineagestsvgz) (final output file)

#### `download_and_convert_all_sources`
##### Input files
None

##### Helper scripts
* [XmlToTabConverter.jar](xml-to-tab-converter-jar)
* [WriteToChunk.js](write-to-chunk-js)

##### Implementation
This function will check if a valid Unipept index already exists for each of the provided database types (and URLs).
If this is not the case, a new index will be created for each new database.

The function checks the cache E-Tag that is present on the database source URL in order to detect if the current version of the database is outdated.

##### Output
For each of the input database types (and URLs), the function will create a matching reusable [Unipept Database Index](unipept-database-index) folder.


#### `create_tables_and_filter`
This function simply chains [`filter_sources_by_taxa`](#filter-sources-by-taxa) and [`create_most_tables`](#create-most-tables) together.


#### `filter_sources_by_taxa`
##### Input files
* [Unipept Database Index](unipept-database-index)

##### Helper scripts
* [`filter_taxa.sh`](filter-taxa-sh)

##### Implementation
This function will reproduce all proteins from the input Unipept Database Index on `stdout` that are associated with one of the taxa that are provided by the `TAXA` variable.
Note that proteins associated with a taxon that is a child of one of the `TAXA` variables will also be kept in the output.

##### Output
* **`stdout`**: Produces a TSV on `stdout` containing one protein per line, according to the format described [here](unipept-database-index#chunk-structure).


#### `create_most_tables`
##### Input files
* **`stdin`**: Reads a TSV from `stdin` containing one protein per line, according to the format described [here](unipept-database-index#chunk-structure).
* [`taxons.tsv.gz`](final-output-files#taxonstsvgz) (final output file)
 
##### Helper scripts
* [`TaxonsUniprots2Tables.jar`](taxons-uniprots-2-tables-jar)

##### Implementation
This function reads in all protein data from `stdout` and passes it onto the helper program listed above.
After parsing the TSV from the input, `TaxonsUniprots2Tables.jar` will generate a collection of compressed TSV-files that will be used further along this script.
The most important of these is the `peptides.tsv.gz` file, which contains a list of all tryptic peptides that are the result of the in-silico tryptic digest that is performed by `TaxonsUniprots2Tables.jar`.

##### Output files
* [`uniprot_entries.tsv.gz`](final-output-files#uniprotentriestsvgz) (final output file)
* [`ec_cross_references.tsv.gz`](final-output-files#eccrossreferencestsvgz) (final output file)
* [`go_cross_references.tsv.gz`](final-output-files#gocrossreferencestsvgz) (final output file)
* [`interpro_cross_references.tsv.gz`](final-output-files#interprocrossreferencestsvgz) (final output file)
* [`peptides.tsv.gz`](intermediary-files#peptidestsvgz) (intermediary file)

#### `join_equalized_pepts_and_entries`
##### Input files
* [`peptides.tsv.gz`](intermediary-files#peptidestsvgz) (intermediary file)
* [`uniprot_entries.tsv.gz`](final-output-files#uniprotentriestsvgz) (final output file)

##### Helper scripts
None

##### Implementation
This function starts by creating two FIFO files and writing data to them:

1. **peptides_eq**: By reading in the intermediary file [`peptides.tsv.gz`](intermediary-files#peptidestsvgz) and extracting only the equalized peptide sequence and the associated UniProt entry ID, we end up with this data for `peptides_eq` (each line consists of the UniProt entry ID and equalized peptide sequence):

```tsv
000000000001	GGLSVPGPMGPSGPR
000000000001	GLPGPPGPGPQGFQGPPGEPGEPGSSGPMGPR
000000000001	GPPGPPGK
```

2. **entries_eq**: By reading in the final output file [`uniprot_entries.tsv.gz`](final-output-files#uniprotentriestsvgz) and extracting only the UniProt entry ID and the associated NCBI taxon ID, we end up with this data for `entries_eq` (each line consists of the UniProt entry ID and the NCBI taxon ID):

```tsv
000000000001	2546662
000000000002	2546656
000000000003	2591764
000000000004	2546663
000000000005	2587412
```

3. The third step in the implementation of this function takes care of joining both of the files generated above by UniProt entry ID (effectively coupling equalized peptide sequences and NCBI taxa IDs) and then sorting the output file by peptide sequence. The final rresult is written to the intermediary file [`aa_sequence_taxon_equalized.tsv.gz`](intermediary-files#aasequencetaxonequalizedtsvgz):

```tsv
AAAAA	1063
AAAAA	243160
AAAAA	271848
AAAAA	272560
AAAAA	31716
AAAAA	32037
```

##### Output files
* [`aa_sequence_taxon_equalized.tsv.gz`](intermediary-files#aasequencetaxonequalizedtsvgz) (intermediary file)


#### `join_original_pepts_and_entries`
##### Input files
* [`peptides.tsv.gz`](intermediary-files#peptidestsvgz) (intermediary file)
* [`uniprot_entries.tsv.gz`](final-output-files#uniprotentriestsvgz) (final output file)

##### Helper scripts
None

##### Implementation
This function is very similar to [`join_equalized_pepts_and_entries`](#joinequalizedpeptsandentries), but joins the original peptide sequences (where I and L are considered to be different) with NCBI taxa IDs (instead of the equalized peptide sequences).

##### Output files
* [`aa_sequence_taxon_original.tsv.gz`](intermediary-files#aasequencetaxonoriginaltsvgz) (intermediary file)


#### `number_sequences`
##### Input files
* [`aa_sequence_taxon_equalized.tsv.gz`](intermediary-files#aasequencetaxonequalizedtsvgz) (intermediary file)
* [`aa_sequence_taxon_original.tsv.gz`](intermediary-files#aasequencetaxonoriginaltsvgz) (intermediary file)

##### Helper scripts
None

##### Implementation
This function starts by creating two FIFO files and writing data to them:

1. **equalized**: By reading in the intermediary file [`aa_sequence_taxon_equalized.tsv.gz`](intermediary-files#aasequencetaxonequalizedtsvgz), this function will extract the first column (containing the peptide sequences), sorts them and writes only the unique equalized peptides to `equalized`.
```tsv
AAAAA
AAAAAA
AAAAAAAAA
AAAAAAAAAAAAAAAAAAAAQAQATSSYPSALSPGSK
AAAAAAAAAAAAAAAAGATCLER
AAAAAAAAAAAAAAAAGVGGMGELGVNGEK
AAAAAAAAAAAAAAAASAGGK
AAAAAAAAAAAAAAAGAAGK
AAAAAAAAAAAAAAAGAGAGAK
```

2. **original**: By reading in the intermediary file [`aa_sequence_taxon_original.tsv.gz`](intermediary-files#aasequencetaxonequalizedtsvgz), this function will extract the first column (containing the peptide sequences), sorts them and writes only the unique original peptides to `original`

3. Finally, both these temporary FIFO files are combined and only the unique sequence (over the two files) are kept, alphabetically sorted, numbered and written to the intermediary file [`sequences.tsv.gz`](intermediary-files#sequencestsvgz):

```tsv
1	AAAAA
2	AAAAAA
3	AAAAAAAAA
4	AAAAAAAAAAAAAAAAAAAAQAQATSSYPSAISPGSK
5	AAAAAAAAAAAAAAAAAAAAQAQATSSYPSALSPGSK
6	AAAAAAAAAAAAAAAAGATCLER
7	AAAAAAAAAAAAAAAAGVGGMGELGVNGEK
8	AAAAAAAAAAAAAAAASAGGK
```

##### Output files
[`sequences.tsv.gz`](intermediary-files#sequencestsvgz) (intermediary file)

