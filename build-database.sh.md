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

### Implementation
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
1       root    no rank 1
2       Bacteria        superkingdom    131567
6       Azorhizobium    genus   335928
7       Azorhizobium caulinodans        species 6
9       Buchnera aphidicola     species 32199
```
* `lineages.tsv.gz`: A file containing all NCBI taxa ID's and a link to each parent node in the NCBI taxonomy on every supported rank of the taxonomy.
```
1       \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N       \N      \N      \N      \N      \N      \N      \N      \N
2       2       \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N      \N       \N      \N      \N      \N      \N      \N      \N      \N
6       2       \N      \N      \N      1224    \N      \N      28211   \N      \N      356     \N      \N      \N      335928  \N      \N      \N      6\N      \N      \N      \N      \N      \N      \N      \N
```

## download_and_convert_all_sources
### Input
* `DB_TYPES_ARRAY`: An array containing all database types that should be parsed and downloaded (= SwissProt, TrEMBL).
* `DB_SOURCES_ARRAY` An array containing the source URLs for each of the database types provided earlier.

### Implementation
This function will check if a valid Unipept index already exists for each of the provided database types (and URLs).
If this is not the case, a new index will be created for each new database.

The function checks the cache E-Tag that is present on the database source URL in order to detect if the current version of the database is outdated.

### Output
This function produces a reusable Unipept index folder. 
The Unipept index folder contains a collection of smaller, zipped files containing lines sorted by taxon identifier.
Each of these chunk files looks like this:

```
P19871  MTNRLQGKVALVTGGASGVGLEVVKLLLGEGAKVAFSDINEAAGQQLAAELGERSMFVRHDVSSEADWTLVMAAVQRRLGTLNVLVNNAGILLPGDMETGRLEDFSRLLKINTESVFIGCQQGIAAMKETGGSIINMASVSSWLPIEQYAGYSASKAAVSALTRAAALSCRKQGYAIRVNSIHPDGIYTPMMQASLPKGVSKEMVLHDPKLNRAGRAYMPERIAQLVLFLASDESSVMSGSELHADNSILGMGL   3-beta-hydroxysteroid dehydrogenase     121      1.1.1.51        GO:0035410;GO:0047045;GO:0047035;GO:0008202     IPR036291;IPR020904;IPR002347   swissprot       285
Q06191  MTINATVKEAGFRPASRISSIGVSEILKIGARAAAMKREGKPVIILGAGEPDFDTPDHVKQAASDAIHRGETKYTALDGTPELKKAIREKFQRENGLAYELDEITVATGAKQILFNAMMASLDPGDEVVIPTPYWTSYSDIVQICEGKPILIACDASSGFRLTAQKLEAAITPRTRWVLLNSPSNPSGAAYSAADYRPLLDVLLKHPHVWLLVDDMYEHIVYDAFRFVTPARLEPGLKDRTLTVNGVSKAYAMTGWRIGYAGGPRALIKAMAVVQSQATSCPSSVSQAASVAALNGPQDFLKERTESFQRRRNLVVNGLNAIEGLDCRVPEGAFYTFSGCAGVARRVTPSGKRIESDTDFCAYLLEDSHVAVVPGSAFGLSPYFRISYATSEAELKEALERISAACKRLS        Aspartate aminotransferase      96       2.6.1.1 GO:0005737;GO:0004069;GO:0030170;GO:0009058     IPR004839;IPR004838;IPR015424;IPR015421;IPR015422       swissprot       382
P84887  MRWLDKFGESLSRSVAHKTSRRSVLRSVGKLMVGSAFVLPVLPVARAAGGGGSSSGADHISLNPDLANEDEVNSCDYWRHCAVDGFLCSCCGGTTTTCPPGSTPSPISWIGTCHNPHDGKDYLISYHDCCGKTACGRCQCNTQTRERPGYEFFLHNDVNWCMANENSTFHCTTSVLVGLAKN   Aralkylamine dehydrogenase light chain  77      1.4.9.2 GO:0042597;GO:0030058;GO:0030059;GO:0009308     IPR016008;IPR036560;IPR013504;IPR006311  swissprot       511
```

Each line thus consists of the following columns:

* **Protein identifier**: UniProt Accession number.
* **Protein sequence**
* **Protein name**
* **Version (entry)**: Version number of this entry as reported by UniProt
* **Associated EC-numbers**: Semicolon-separated list of EC-numbers associated with this protein.
* **Associated GO-terms**: Semicolon-separated list of GO-terms associated with this protein.
* **Associated InterPro-entries**: Semicolon-separated list of InterPro-entries associated with this protein.
* **Database type name**: Either SwissProt or TrEMBL.
* **Associated taxon ID**: NCBI ID of the taxon associated with this protein.