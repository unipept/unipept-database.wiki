# When a database deploy goes wrong

Symptom, cause, what to do. The messages are quoted as the scripts print them. The scripts stop
before they change anything the API serves, so a failure below leaves the host serving what it
served before, unless the section says otherwise.

## First: what does the host serve?

On the host, as `unipept`:

```bash
curl -s 'localhost:9200/_cat/aliases/uniprot_entries?h=index'                         # the proteins
sed -n 's/^INDEX_LOCATION=//p' /opt/unipept-api/etc/unipept-api.env                   # the files
/opt/unipept-database/bin/verify.sh --uniprot-version 2026-03                         # a release, whole?
/opt/unipept-database/bin/load.sh --uniprot-version 2026-03 --check                   # its proteins, loaded?
curl -s 'localhost:9200/_cat/indices/uniprot_entries*?v&h=index,status,docs.count'    # every release's index
```

## Any script

**`do not run this as root. Run it as unipept, for example: sudo -iu unipept.`**
Every script but the installer runs as `unipept`: a database root writes is one the next run as
`unipept` cannot replace. Run it again with `sudo -iu unipept`. Files a run as root left in the
output directory are handed back to `unipept` by running the installer again.

**`<flag> requires a value.`**, **`unknown option`**, **`a UniProtKB version is written YYYY-MM`**
A mistyped command. Nothing was done. `--help` lists the options.

## Building

**`/mnt/data/uniprot-2026-03 already exists. This build is in /mnt/data/.build; pass --replace to replace it.`**
The release UniProtKB published is one the host already has. The new build is kept whole in
`.build/`. Keep the old one and remove `.build/`, or build again with `--replace`.

**`the pipeline wrote no <table>.tsv.lz4`**, **`the build is missing files the API needs.`**
The pipeline or the index build finished without everything the API opens. The lines above the
message name what; nothing was put in place. Look at the pipeline's output for the step that
failed, and build again.

**The build stopped with `Error: the script experienced an error ...`**
A step failed; the command, its exit status and its line are printed below it. The host keeps the
database it had. Fix the cause and build again: a build starts over, from an empty `.build/`.

## Checking: `verify.sh`

It reports every problem rather than the first. Exit status 1: something is missing, empty or
unreadable; 3: the release is not there at all.

**`FAIL <file> is missing`**, **`is empty`**, **`is not readable`**
A copy or a build that did not finish, or files `unipept` cannot read. A copy is made again with
`clone.sh --replace`, or `distribute.sh --replace`.

**`FAIL the directory says 2026-03 and .version says 2025-11`**
The directory holds another release than its name says. Do not serve it: build or copy that
release again.

**`WARN kmer_table.bin is missing; the API runs without it and searches are slower`**
Not a failure: a database built before the k-mer table existed.

## Distributing: `distribute.sh`

**`selma.ugent.be does not have a whole 2026-03. Build it there with .deploy/build.sh first; this script does not build.`**
The source does not have the release, or not all of it. The lines above say what `verify.sh` found
there.

**`cannot reach, or find the scripts installed on: patty. Nothing was changed; .deploy/opensearch/install.sh installs them.`**
This machine cannot log in to that server as `unipept`, or the server has no
`/opt/unipept-database`. Try `ssh unipept@patty.ugent.be true`; the port and key come from
`~/.ssh/config`. A server without the scripts needs the installer.

**`these cannot clone 2026-03 from selma.ugent.be: patty. Nothing was changed; run clone.sh --check there to see why.`**
That server's own settings cannot copy from the source. On it, as `unipept`:

```bash
/opt/unipept-database/bin/clone.sh --check --remote-address selma.ugent.be --uniprot-version 2026-03
```

Usually `LOCAL_SSH_KEY` is not set in its `deploy.conf`, its key is not in the source's
`authorized_keys`, the source's host key is not known yet, or the source listens on another port
than `REMOTE_PORT`.

**A row in the table is not `ready`**

| Row | What happened | What to do |
| --- | --- | --- |
| `broken - its copy fails verification; --replace copies it again` | the server has the release, and it is not whole | look with `verify.sh` there; `--replace` copies it again |
| `failed - the copy failed` | `clone.sh` failed; its output is above the table | fix the cause, run `distribute.sh` again |
| `copied failed the load failed`, or `had failed ...` | the copy is there, the load failed; its output is above the table | see [Loading](#loading-loadsh), run `distribute.sh` again |
| `copied failed could not reach it to load` | the server stopped answering after its copy | run `distribute.sh` again when it answers |

A rerun passes over what every server already has, so it only does what is left.

## Copying: `clone.sh`

**`/mnt/data/uniprot-2026-03 already exists. Pass --replace to replace it.`**
The host has that release. `--replace` copies it again; the copy is only put in place once whole.

**`the database on selma.ugent.be is missing files the API needs, or is not the version it is named after.`**
The source's own copy is not whole. Nothing was copied. Look at it there with `verify.sh`.

**`the remote has a k-mer table and the copy does not`**, **`the copy is missing files the API needs ...`**
The copy lost files on the way. The host keeps what it had; copy again.

**`could not ask selma.ugent.be whether it has a k-mer table, so cannot tell whether the copy lost one.`**
The connection to the source dropped after the copy. Copy again.

## Loading: `load.sh`

**`WARN OpenSearch's disk is 88% full, past its 85% watermark. ...`**
Old releases fill the disk. The load still runs, but at 95% OpenSearch makes every index read-only
and a load fails part way. Remove old releases with `prune.sh`, see
[Releasing a new database](Releasing-a-new-database#4-clean-up-old-releases).

**`... is missing files the API needs, or is not the version it is named after.`**, **`... has no tables/uniprot_entries.tsv.lz4 to load.`**
Nothing was loaded. See [Checking](#checking-verifysh). A database whose entries table is gone
cannot be loaded; copy it again from a host that has it.

**The load stopped part way: `Error: ... line <n> ...` with `--skip`**
The loader names the row to continue at. Continue rather than start again:

```bash
/opt/unipept-database/bin/load.sh --uniprot-version 2026-03 --skip <rows>
```

Until it finishes, the index is not marked as loaded to the end, and nothing activates it.

**`there is no uniprot_entries-2026-03 to continue. Load it from the start, without --skip.`**
`--skip` continues an index that is there. Load without it.

**`uniprot_entries-2026-03 is the index the API queries through uniprot_entries. Reloading it empties the API's search until the load finishes; pass --replace-live to do so anyway.`**
That release is the one the API serves. Reloading it drops it first. Only with
`--replace-live`, and knowing the protein search answers from a partial index until it is done.

**`OpenSearch is not reachable at http://localhost:9200. Start it and run this again.`**
`sudo systemctl status opensearch`, and `journalctl -u opensearch`.

## Switching: `activate.sh`

The alias stays where it was after each of these.

| Message | Cause |
| --- | --- |
| `there is no index uniprot_entries-2026-03 to activate. Load it with .deploy/load.sh first.` | the release was never loaded on this host |
| `uniprot_entries-2026-03 holds no documents, so the API would find no protein. Load it again.` | an empty index |
| `uniprot_entries-2026-03 was not loaded to the end. Continue its load with --skip, or load it again.` | a load that stopped part way |
| `uniprot_entries-2026-03 was not ready within 120 seconds.` | opening a closed index, or cloning the old one, took longer; run it again |
| `uniprot_entries-legacy is there and is not a copy of uniprot_entries, ...` | an index of that name that the first switch did not make; delete it if it is not needed |

## Removing: `prune.sh`

It removes nothing whenever it cannot tell what the API serves:

| Message | Cause |
| --- | --- |
| `uniprot_entries is not an alias for a version's index, ...` | a host that has not had its first switch; see [Migrating a host](Migrating-a-host-to-the-new-deploy#6-the-first-switch) |
| `cannot read /opt/unipept-api/etc/unipept-api.env, ...` | run it as `unipept`, who owns that file |
| `INDEX_LOCATION in /opt/unipept-api/etc/unipept-api.env is '...', which names no version, ...` | the API serves a database outside `<OUTPUT_DIR>/uniprot-<version>` |

## Installing: `install.sh`

**`OpenSearch 3.1.0 is installed and this script pins 2.19.6, another major version. That upgrade cannot be undone, so this does not make it; ...`**
The host runs another major version than the pin. Moving between major versions is a decision of
its own; to keep the host where it is, the pin would have to be a release of its major version. See
[Migrating a host](Migrating-a-host-to-the-new-deploy#1-opensearchs-version).

**`OpenSearch 2.19.9 is installed, newer than the 2.19.6 this script pins, and OpenSearch cannot go back. Raise the pin to 2.19.9 or later.`**
The host is ahead of the pin. Raise `OPENSEARCH_VERSION` in `.deploy/opensearch/version.sh` and
let the OpenSearch suite run against it.

**`/opt/unipept-database/etc/deploy.conf can be written by someone other than root, ...`**
The installer runs as root and reads that file. Look at what is in it, then
`sudo chown root: … && sudo chmod 0644 …`.

**`the data directory ... does not exist.`**, **`the log directory ... does not exist.`**
`opensearch.yml` or `--data-dir`/`--log-dir` name a directory that is not there. The configuration
was left as it was.

**`OpenSearch did not answer at http://127.0.0.1:9200 within 180 seconds. See: journalctl -u opensearch`**
It did not start. The journal says why; an error about the setting `plugins.security.disabled` there
is a host whose security plugin was deleted, see
[Migrating a host](Migrating-a-host-to-the-new-deploy#2-the-security-plugin).
