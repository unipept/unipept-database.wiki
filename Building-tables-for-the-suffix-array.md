> [!NOTE]
> To build a database the API serves, use `.deploy/build.sh`, as in
> [Releasing a new database](Releasing-a-new-database). It runs this pipeline, builds the suffix
> array from it, and puts the result where the API and the other scripts expect it. This page is the
> pipeline on its own, for working on it.

`./pipelines/suffix-array/build.sh` generates the tables (`tsv.lz4` files) the Unipept suffix array
and the API's datastore are built from.

## Usage
```sh
./pipelines/suffix-array/build.sh [OPTIONS]
```

### Required options
* `--output-dir`: Directory to save the output files.

### Optional options
* `--database-sources`: Comma-separated list of database sources, `swissprot`, `trembl` or both (default: `swissprot,trembl`).
* `--temp-dir`: Temporary directory for intermediate files (default: `/tmp`).
* `--help`: Prints the help message.

### Examples
```sh
./pipelines/suffix-array/build.sh --database-sources swissprot,trembl --output-dir /path/to/output
./pipelines/suffix-array/build.sh --database-sources swissprot --output-dir /path/to/output --temp-dir /custom/tmp
```

## Output
In the output directory:

* `uniprot_entries.tsv.lz4`
* `taxons.tsv.lz4`
* `lineages.tsv.lz4`
* `interpro_entries.tsv.lz4`
* `go_terms.tsv.lz4`
* `ec_numbers.tsv.lz4`
* `proteomes.tsv.lz4`
* `.version`, the UniProtKB release the tables were built from, written as `YYYY.MM`

Their contents are described in [Final output files](Final-output-files), and the sources they are
built from in [Input files](Input-files).

## Running it

It needs the Rust toolchain the repository pins, and `curl`, `uuidgen`, `pv`, `lz4`, `pigz` and
`xmllint`; it checks for them when it starts. A full build of Swiss-Prot and TrEMBL takes a long
time and a lot of disk, about a terabyte for the temporary files, so run it in `tmux` or `screen`,
with `--temp-dir` on a volume with room.

Every source it downloads can be read from somewhere else, a mirror or a local file, by setting an
environment variable; see [Input files](Input-files#reading-a-source-from-elsewhere).
