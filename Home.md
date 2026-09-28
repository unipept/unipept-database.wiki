Welcome to the Unipept Database wiki.
This repository contains all code that orchestrates the construction and structure of the Unipept Database, a peptide-centric database derived from the UniProtKB-resource which ultimately powers the Unipept metaproteomics analysis platform (see https://unipept.ugent.be).

# Deploying a database

How a UniProtKB release reaches the Unipept API, written as run sheets to follow step by step. The
scripts are in [`.deploy/`](https://github.com/unipept/unipept-database/tree/master/.deploy), and
their reference documentation is
[`.deploy/README.md`](https://github.com/unipept/unipept-database/blob/master/.deploy/README.md).

* [Releasing a new database](Releasing-a-new-database) — build it, put it on every API server,
  switch the API to it, clean up, go back
* [Setting up a database host](Setting-up-a-database-host) — once per host, before its first
  database
* [Migrating a host to the new deploy](Migrating-a-host-to-the-new-deploy) — a host that already
  serves, moved off the old manual setup
* [When a database deploy goes wrong](When-a-database-deploy-goes-wrong) — symptom, cause, what to
  do

## Reference

* [Set up and configure OpenSearch](Setup-and-configure-OpenSearch) — what the installer sets up
* [Build and import proteins into OpenSearch](Build-and-import-proteins-into-OpenSearch) — loading
  and switching on one host
* [Building tables for the suffix array](Building-tables-for-the-suffix-array) — the pipeline on its
  own
* [Building the UMGAP indexes](Building-the-UMGAP-indexes)
* [Input files](Input-files) and [Final output files](Final-output-files)

# Rust Utils Workspace

Since `pipelines/suffix-array/build.sh` and `pipelines/umgap/build.sh` are shell-scripts that have a very complex task to adhere to, we have developed a list of helper tools (written in Rust) that are invoked by the main script and that each have a very specific function.
This Rust workspace consists of a collection of libraries and executables, and serves as a toolkit for parsing and transforming datasets from sources like UniProt and NCBI. Below you can find an overview of all utilities (the crates in the `crates/` directory of the workspace).

## Structure
The workspace includes:

### 📚 Libraries
- [`dat-parser`](https://github.com/unipept/unipept-database/blob/master/crates/dat-parser/README.md): Parses UniProt `.dat` files to extract relevant metadata and annotations.
- `tables-generator`: Converts parsed data into tables for SA or database construction.
- `ncbi`: Provides some NCBI-specific structs for taxa and their current ranks. If NCBI updates 
their ranks, only this library will need to be updated.
- `utils`: Shared utility functions and helper tools used across the pipeline.

### ⚙️ Executables
- `function-calculator`: Performs functional aggregation of sequences.
- `lca-calculator`: Computes the Lowest Common Ancestor (LCA) for taxonomic entries.
- `taxdmp-parser`: Parses NCBI `taxdump` files.
- `uniprot-parser`: Parses UniProt `dat` files and returns structured entry data.
- `uniprot-parser-tryptic`: Parses UniProt `dat` files and returns structured entry and (tryptic) sequence data.

## 🛠️ Building the Workspace
To build everything in this workspace:
```sh
cargo build --release
```

### Build a Specific Package
From the root directory, run:
```sh
cargo build -p <package_name>
```
Replace `<package_name>` with the name of any crate, such as `dat-parser`.