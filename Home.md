Welcome to the Unipept Database wiki.
This repository contains all code that orchestrates the construction and structure of the Unipept Database, a peptide-centric database derived from the UniProtKB-resource which ultimately powers the Unipept metaproteomics analysis platform (see https://unipept.ugent.be).

# Guides
* [Building tables for the suffix array](https://github.com/unipept/unipept-database/wiki/Building-tables-for-the-suffix-array)
* [Building the UMGAP indexes](https://github.com/unipept/unipept-database/wiki/Building-the-UMGAP-indexes)

# Helper scripts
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