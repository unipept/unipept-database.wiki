The proteins of a release are loaded into the host's OpenSearch from the table the build writes
beside it, `${OUTPUT_DIR}/uniprot-<version>/tables/uniprot_entries.tsv.lz4`. On a server,
`distribute.sh` does this for every host at once, see
[Releasing a new database](Releasing-a-new-database); this page is the load on one host.

# Loading a release

As `unipept`, in `tmux` or `screen`, since a full load takes hours:

```bash
/opt/unipept-database/bin/load.sh --uniprot-version 2026-03
```

Without `--uniprot-version` it loads the newest release under `OUTPUT_DIR`. It checks the release
as `verify.sh` does and refuses one that fails, then loads its proteins into an index of their own,
`uniprot_entries-2026-03`.

**This changes nothing the API answers.** The API queries `uniprot_entries`, an alias for one of
those indices, and a load never moves it. A load that fails can be run again at any time.

The loader marks the index once its last row is in. Whether a release is loaded to the end:

```bash
/opt/unipept-database/bin/load.sh --uniprot-version 2026-03 --check
```

Before it loads, `load.sh` warns when OpenSearch's disk is past its low watermark. See
[Releasing a new database](Releasing-a-new-database#4-clean-up-old-releases).

# Continuing a load that stopped

A load that stops names the row it stopped at. Continue it rather than start over; the index is
kept as it is:

```bash
/opt/unipept-database/bin/load.sh --uniprot-version 2026-03 --skip 120000000
```

`--skip` needs the index it continues, and refuses to start one.

# Switching the API to it

```bash
/opt/unipept-database/opensearch/activate.sh --index-name uniprot_entries-2026-03
```

It points the alias at the index in one request, so the API never finds the name missing, and
refuses an index that is not there, holds no documents, or was not loaded to the end. The index it
switched away from is closed, which frees its memory and keeps its data: going back is activating
that one again.

This moves the proteins only. The API's files follow `INDEX_LOCATION` in its environment file; see
[Releasing a new database](Releasing-a-new-database#3-switch-the-api-to-it) for moving both.

`load.sh --activate` loads and then switches, in one go.

# Reloading the release the API serves

Refused, since the loader drops the index before it writes it, and the API would search a partial
index until the load finishes. `--replace-live` does it anyway.

# The loader itself

`load.sh` calls `opensearch/load.sh`, which can be run on its own:

```bash
/opt/unipept-database/opensearch/load.sh --uniprot-entries /mnt/data/uniprot-2026-03/tables/uniprot_entries.tsv.lz4 \
    --index-name uniprot_entries-2026-03
```

| Flag | |
| --- | --- |
| `--uniprot-entries FILE` | the `uniprot_entries.tsv.lz4` to load, required |
| `--index-name NAME` | the index to drop, create and fill, default `uniprot_entries` |
| `--opensearch-url URL` | default `http://localhost:9200` |
| `--skip ROWS` | continue a load that stopped, keeping the index |
| `--replace-live` | allow reloading the index the alias points at |
| `--check-complete` | load nothing: exit 0 if `--index-name` was loaded to the end |

Once `uniprot_entries` is an alias, loading into that name is refused: load into a versioned index
and switch the alias.
