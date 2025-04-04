In order to generate all input tables (`tsv.lz4` files) required to build the Unipept suffix array, you can use the `./scripts/generate_sa_tables.sh` script.

## Usage
```sh
Usage: ./scripts/generate_sa_tables.sh [OPTIONS]
```

### Required config values
* `--output-dir`: Directory to save the output files.

### Optional config values
* `--database-sources`: Comma-separated list of database sources ('swissprot', 'trembl'), (optional, default: 'swissprot,trembl').
* `--temp-dir`: Temporary directory for intermediate files (optional, default: '/tmp').
* `--help`: Prints this help message.

### Examples
```sh
./scripts/generate_sa_tables.sh --database-sources swissprot,trembl --output-dir /path/to/output
./scripts/generate_sa_tables.sh --database-sources swissprot --output-dir /path/to/output --temp-dir /custom/tmp
```

## Output
After successful execution, this script generates the following files that can be used to construct a suffix array:

* `uniprot_entries.tsv.lz4`
* `taxons.tsv.lz4`
* `lineages.tsv.lz4`
* `interpro_entries.tsv.lz4`
* `go_terms.tsv.lz4`
* `ec_numbers.tsv.lz4`
* `.version`
