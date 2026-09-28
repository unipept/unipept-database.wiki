# Releasing a new database

The run sheet for putting a new UniProtKB release behind the Unipept API: build it once, put it on
every API server, switch the API to it, and clean up. Follow it top to bottom, including the checks.

* First time on a host? [Setting up a database host](Setting-up-a-database-host)
* A host that already serves from the old manual setup? [Migrating a host to the new deploy](Migrating-a-host-to-the-new-deploy)
* Something failed? [When a database deploy goes wrong](When-a-database-deploy-goes-wrong)

## What a database is

A database is one directory per UniProtKB release, `uniprot-<version>` under the host's
`OUTPUT_DIR`, for example `/mnt/data/uniprot-2026-03`, plus that release's proteins in the host's
OpenSearch:

| Part | Where | Read by |
| --- | --- | --- |
| the suffix array and datastore | `${OUTPUT_DIR}/uniprot-<version>/suffix-array/` | the API, through `INDEX_LOCATION` |
| the proteins | the OpenSearch index `uniprot_entries-<version>` | the API, through the alias `uniprot_entries` |
| the table the proteins are loaded from | `${OUTPUT_DIR}/uniprot-<version>/tables/uniprot_entries.tsv.lz4` | `load.sh` |

A release is **built once**, on one host, and **copied** to every other host. Building, copying and
loading change nothing the API serves: a new release lands beside the one in use, in a directory
and an index of its own. Only two things switch the API to it, and they are separate steps:

* `opensearch/activate.sh` points the `uniprot_entries` alias at the new index, on one host;
* `INDEX_LOCATION` in the API's environment file, picked up by the API's rollout.

| Script | Where it runs | As |
| --- | --- | --- |
| `.deploy/build.sh` | a clone of this repository on the build host | `unipept` |
| `.deploy/distribute.sh` | a clone of this repository, on any machine that reaches every host over ssh | a user that can log in to every host as `unipept` |
| `clone.sh`, `load.sh`, `verify.sh`, `prune.sh` | `/opt/unipept-database/bin/` on every host | `unipept` |
| `opensearch/activate.sh` | `/opt/unipept-database/opensearch/` on every host | `unipept` |

Everything but `.deploy/opensearch/install.sh` refuses to run as root. Their reference
documentation is [`.deploy/README.md`](https://github.com/unipept/unipept-database/blob/master/.deploy/README.md);
this page does not repeat it.

The copy and the load each take hours, and a build takes days. Run every step below in `tmux` or
`screen`, so a dropped connection does not end it.

---

## 1. Build on the build host

As `unipept`, in the clone of this repository on the build host:

```bash
sudo -iu unipept
cd ~/unipept-database && git switch master && git pull
tmux new -s build
.deploy/build.sh
```

`build.sh` downloads the current UniProtKB release and every other source, builds the tables, the
suffix array and the datastore, and puts the result in `${OUTPUT_DIR}/uniprot-<version>`. The
version is the release UniProtKB published, read from the download, not something you pass.

* It builds in `${OUTPUT_DIR}/.build/` and renames that into place only once it is whole, so the
  host never has half a database under the version's name.
* A release that is already there stops it, keeping its result in `.build/`. `--replace` lets it
  take that version's place.
* `SCRATCH_DIR`, `$HOME` unless set, holds the unipept-index clone and its cargo target, a few
  gigabytes. Everything else goes under `OUTPUT_DIR`, which needs room for about a terabyte during
  a full build, and for two databases at the moment it finishes.
* `--database-sources swissprot` builds from Swiss-Prot alone, leaving TrEMBL out.

It ends with:

```
The database is ready in /mnt/data/uniprot-2026-03. Load its proteins with: .deploy/load.sh --uniprot-version 2026-03
```

**Check it.** From the installed scripts:

```bash
/opt/unipept-database/bin/verify.sh --uniprot-version 2026-03
cat /mnt/data/uniprot-2026-03/suffix-array/build-info.txt
```

`verify.sh` exits 0 and ends with `The database has every file the API needs.` `build-info.txt`
records the UniProtKB version, the commit of this repository, the commit of unipept-index the build
used, and the sources.

## 2. Put it on every API server

From a clone of this repository on a machine that reaches the build host and every server over ssh
as `unipept`, with `.deploy/servers.conf` listing the servers (see
[Setting up a database host](Setting-up-a-database-host#the-machine-that-distributes)):

```bash
tmux new -s distribute
.deploy/distribute.sh --uniprot-version 2026-03 --from selma.ugent.be
```

It checks, before it touches any server, that the build host has the release whole, that every
server answers and has the scripts installed, and that every server that needs a copy could make
one: `clone.sh --check` there, with that server's own settings. Then, one server at a time, it
copies the release with that server's `clone.sh` where it is missing and loads its proteins with
that server's `load.sh` where they are not loaded to the end. It never builds.

It ends with a table:

```
SERVER       FILES    PROTEINS  RESULT
patty        copied   loaded    ready
selma        had      had       ready
rick         copied   loaded    ready
```

| Column | Values |
| --- | --- |
| FILES | `had`: already there and whole · `copied` · `broken`: there and failing verification, left alone · `failed` |
| PROTEINS | `had`: already loaded to the end · `loaded` · `failed` · `-`: not attempted |

Exit status 0 means every server is `ready`. A failed server does not stop the others; **run it
again** once the cause is fixed, and it passes over what every server already has. A `broken` copy
is only replaced with `--replace`.

**Check a server by hand:**

```bash
/opt/unipept-database/bin/verify.sh --uniprot-version 2026-03
/opt/unipept-database/bin/load.sh --uniprot-version 2026-03 --check
```

Nothing the API serves has changed yet.

## 3. Switch the API to it

Two things move, on every server, and nothing moves both at once:

* the **proteins**: point the `uniprot_entries` alias at the new index, on each server's own
  OpenSearch;
* the **files**: `INDEX_LOCATION` in `/opt/unipept-api/etc/unipept-api.env`, which the API reads when
  it starts.

From the moment a server's alias moves until its API restarts on the new files, that server answers
with the proteins of the new release and the files of the old one. Keep that window short: do both
in one sitting.

1. On **every** server, set `INDEX_LOCATION` to the new release, and check it, as in
   [Switch to a new index](https://github.com/unipept/unipept-api/wiki/Deploying-the-Unipept-API#5-switch-to-a-new-index)
   on the unipept-api wiki. Nothing changes until the API restarts.

2. On every server, as `unipept`, move the alias:

   ```bash
   /opt/unipept-database/opensearch/activate.sh --index-name uniprot_entries-2026-03
   ```

   It refuses an index that is not there, holds no documents, or was not loaded to the end, and
   switches the alias in one request, so the API never finds the name missing. It closes the index
   the alias pointed at before, which frees its memory and keeps its data, to go back to. Pass
   `--opensearch-url` where OpenSearch is not at `http://localhost:9200`.

   Not `load.sh --activate`: that loads the release again first, which takes hours. It is for a
   host that loads and switches in one go.

   The first time on a host that was loaded before versioned indices, this also keeps the old
   index as `uniprot_entries-legacy`. See
   [Migrating a host to the new deploy](Migrating-a-host-to-the-new-deploy#6-the-first-switch).

3. Roll out the API's current release, which restarts every server on the new files, as the same
   unipept-api page says.

**Check it.** On each server:

```bash
curl -s 'localhost:9200/_cat/aliases/uniprot_entries?h=index'   # uniprot_entries-2026-03
/opt/unipept-api/lib/deploy.sh check | grep index_version       # 2026.03
```

## 4. Clean up old releases

Nothing removes an old release by itself: going back to one is a switch, not a rebuild. What that
costs is disk, and `load.sh` warns before a load once OpenSearch's disk is past its low watermark,
85% unless the cluster says otherwise. At 95% OpenSearch makes every index read-only and a load
running then fails part way.

On each host, as `unipept`, say first what it would remove:

```bash
/opt/unipept-database/bin/prune.sh --keep 1 --dry-run
/opt/unipept-database/bin/prune.sh --keep 1
```

It removes a release's directory and its index together. It always keeps what the API serves, the
alias's release and, on a host that runs the API, the release in `INDEX_LOCATION`, every newer one,
since that is loaded ahead of a switch, and the `--keep` newest ones older than that, to go back to.
When it cannot tell what the API serves, it removes nothing.

## 5. Going back

To the release before, while it is still on the hosts: the same two moves, backwards, on every
server.

1. Set `INDEX_LOCATION` back, as in step 3.1.
2. Point the alias back. The old index is kept closed; activating it opens it again:

   ```bash
   /opt/unipept-database/opensearch/activate.sh --index-name uniprot_entries-2025-11
   ```

3. Roll out the API's current release, as in step 3.3.
