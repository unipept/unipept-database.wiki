Welcome to the Unipept Database wiki.
This repository contains all code that orchestrates the construction and structure of the Unipept Database, a peptide-centric database derived from the UniProtKB-resource which ultimately powers the Unipept metaproteomics analysis platform (see https://unipept.ugent.be).

# Guides
* [Building the database](https://github.com/unipept/unipept-database/wiki/Building-the-database)

# 

# Scripts
## build_database.sh
### Usage
```sh
./scripts/build_database.sh [OPTIONS] -i <INDEX_DIR> -d <TEMP_DIR> <DB_TYPES> <DB_SOURCES> <OUTPUT_DIR>
```

### Required config values
* `DB_TYPES`: Comma-separated list of UniProtKB subsets that should be included in the database build. Valid values: `swissprot`, `trembl`.
* `DB_SOURCES`: Comma-separated list of URLs for each of the selected database sources. Can be provided in either the `.dat.gz` or `.xml.gz` format. Popular source URLs are:
    * swissprot: https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.dat.gz
    * trembl: https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_trembl.dat.gz
* `OUTPUT_DIR`: Final output location where the created `tsv.lz4`-files will be stored.
* `-i`: Unipept index directory. The directory used to store a preprocessed version of the UniProtKB-database, which can be reused if another, filtered, version of the database should be constructed that's derived from the same UniProtKB version.
* `-d`: Temporary directory.

### Optional config values
* `-m`: Maximum memory used by sorting step, default value is `2G`. This parameter needs to be formatted according to the specifications required by the linux sort command (for example: 2G for 2 gigabytes). Note that two sorting processes will be executed in parallel, so keep that in mind when setting this parameter.
* `-f`: Comma-separated list of NCBI taxon IDs for which the associated proteins should be present in the output database, default value is `1`. Proteins not associated to these taxon IDs (or their descendants) will not be present in the output. No filtering is performed if `1` (root taxon ID) is provided.
* `-v`: Enable verbose-mode. Prints more detailed information about what's going on under the hood to stderr.
* `-h`: Display help information for this script.

## Helper scripts
> [!WARNING]
> The list below is currently outdated and will be updated soon.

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