# Introduction
This is the main script that needs to be called in order to start building the Unipept Database.
Internally, it invokes a collection of external helper scripts and tools.
A summary of these tools and what each of those does, can be found on the [homepage](home).

In order to construct the Unipept database, the information from the UniProtKB resource needs to be downloaded, processed and transformed into a new set of tables.
The exact sequence of steps that this data flows through is recorded in the `build-database.sh` script and a description of each of these is discussed below.

# Database construction steps
This section will go through each of the steps required to construct a Unipept database and discusses the input and output for each of those.

## create_taxon_tables
### Input
* URL used for downloading the NCBI taxonomy ZIP dump.

### Transformation
Downloads a dump containing all NCBI taxa identifiers (including associated names and ranks).
Two files of this dump are then further being processed:
* `names.dmp`: Contains all NCBI taxa and the associated name:
```
1	|	all	|		|	synonym	|
1	|	root	|		|	scientific name	|
2	|	Bacteria	|	Bacteria <bacteria>	|	scientific name	|
```
* `nodes.dmp`: Contains all NCBI taxa and the associated rank and lineage:
```
1	|	1	|	no rank	|		|	8	|	0	|	1	|	0	|	0	|	0	|	0	|	0|		|
2	|	131567	|	superkingdom	|		|	0	|	0	|	11	|	0	|	0	|	0	|	0	|0	|		|
```

Both of these files are then handed over to a Java-tool called `NamesNodes2Lineages.jar` which will parse these and produces two tables (one for the taxa themselves, one for the lineages).

### Output
* `taxons.tsv.gz`: A file containing all NCBI taxa ID's, mapped onto the associated name, rank and parent node in the NCBI taxonomy.
```

```
* `lineages.tsv.gz`: A file containing all NCBI taxa ID's and a link to each parent node in the NCBI taxonomy on every supported rank of the taxonomy.
```
```