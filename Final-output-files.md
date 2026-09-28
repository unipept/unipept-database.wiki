The tables `pipelines/suffix-array/build.sh` writes: lz4-compressed, tab-separated, without a header
line. `.deploy/build.sh` builds the suffix array from `uniprot_entries`, puts the other six in the
API's datastore uncompressed, and keeps `uniprot_entries` beside the database for `load.sh`.

# uniprot_entries.tsv.lz4
One protein of UniProtKB per line, with its taxon and its functional annotations.

## Example
```tsv
1	P00001	1	8501	swissprot	Synthetic protein 1	MKTAYIAKQRAWDIQNGKVSTLNETVGENYSAKAAGGKLHCDMPTFAKDEFRGISVNDAWEK	EC:1.1.1.1;GO:0009279;IPR:IPR016364
```

## Columns
1. **id**: a number for this line.
2. **uniprot_accession_number**: the protein's UniProt accession.
3. **version**: the entry's version in UniProt.
4. **taxon_id**: the NCBI taxonomy identifier of its organism.
5. **type**: `swissprot` or `trembl`, the part of UniProtKB it comes from.
6. **name**: the protein's name, as UniProt gives it.
7. **sequence**: its amino acid sequence.
8. **annotations**: its EC numbers, GO terms and InterPro entries, each with its prefix (`EC:`,
   `GO:`, `IPR:`), separated by `;`. A protein without any has `;;`.

The suffix array is built from columns 2, 4, 7 and 8; the loader puts columns 2 to 8 in
OpenSearch.

# taxons.tsv.lz4
One NCBI taxon per line.

## Example
```tsv
1	root	no rank	1	\x01
2	Bacteria	domain	131567	\x01
```

## Columns
1. **id**: the NCBI taxonomy identifier.
2. **name**: its scientific name.
3. **rank**: its NCBI rank, `no rank` for one without.
4. **parent_id**: the identifier of its parent taxon.
5. **valid**: one byte, `\x01` for a taxon Unipept uses and `\x00` for one it does not, and so for
   everything below one it does not. Not used: a name with `uncultured`, `unidentified`,
   `unspecified`, `undetermined`, `sample`, `enrichment culture` or `mixed culture` in it, or ending
   in `metagenome` or `library`; a species named with a digit (a virus excepted), or ending in
   ` sp.` or ` genomosp.`, or with ` bacterium` in its name; and taxa 28384, 48479 and 1869227.
   The rule is `validate` in
   [`crates/taxdmp-parser`](https://github.com/unipept/unipept-database/blob/master/crates/taxdmp-parser/src/taxon_list.rs).

# lineages.tsv.lz4
One line per taxon, with its ancestor at every rank.

## Columns
1. **taxon_id**: the NCBI taxonomy identifier.
2. to 29. one column per rank, from `domain` to `forma`, in the order of the `Rank` enum in
   [`crates/ncbi`](https://github.com/unipept/unipept-database/blob/master/crates/ncbi/src/lib.rs):
   the identifier of the taxon's ancestor at that rank. Negative when that ancestor is not valid,
   `\N` when the lineage has no taxon at that rank.

# ec_numbers.tsv.lz4
One EC number per line, from the Enzyme Commission classes and the ENZYME database.

## Columns
1. **id**: a number for this line.
2. **code**: the EC number, for example `1.1.1.1`, or a class such as `1.1.-.-`.
3. **name**: its name.

# go_terms.tsv.lz4
One GO term per line, alternative identifiers included, each on a line of its own.

## Columns
1. **id**: a number for this line.
2. **go_id**: the GO identifier, for example `GO:0005515`.
3. **namespace**: `biological process`, `molecular function` or `cellular component`.
4. **name**: its name.

# interpro_entries.tsv.lz4
One InterPro entry per line.

## Columns
1. **id**: a number for this line.
2. **code**: the InterPro accession, for example `IPR016364`.
3. **type**: the entry's type, such as `Family` or `Domain`.
4. **name**: its name.

# proteomes.tsv.lz4
One UniProt reference proteome per line, with the proteins in it.

## Columns
1. **id**: a number for this line.
2. **proteome_id**: the UniProt proteome identifier, for example `UP000000001`.
3. **taxon_id**: the NCBI taxonomy identifier of its organism.
4. **protein_count**: the number of proteins UniProt counts in it.
5. **accessions**: the accessions of its proteins in this build, separated by `;`. Empty for a
   reference proteome none of whose proteins is in the build.
