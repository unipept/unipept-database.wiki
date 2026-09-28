# Migrating a host to the new deploy

For a host that already serves a database from the old manual setup: OpenSearch installed by hand,
the proteins loaded straight into `uniprot_entries`, and the scripts run from a clone. A new host
follows [Setting up a database host](Setting-up-a-database-host) instead.

The API keeps serving throughout. Its protein search pauses while OpenSearch restarts, if step 3
changes its configuration, and what it answers only changes at the first switch, at the end, which
keeps what was there to go back to.

## 0. Look before you start

```bash
dpkg-query -W opensearch                                   # the OpenSearch version installed
ls /usr/share/opensearch/plugins/ | grep security          # is the security plugin still there?
grep -h '^-Xm' /etc/opensearch/jvm.options /etc/opensearch/jvm.options.d/* 2>/dev/null
grep '^path\.' /etc/opensearch/opensearch.yml              # where its data and logs are
grep INDEX_LOCATION /opt/unipept-api/etc/unipept-api.env   # on an API server: what it serves
curl -s 'localhost:9200/_cat/indices/uniprot_entries*?v&h=index,status,docs.count,store.size'
```

Each answer decides something below.

## 1. OpenSearch's version

The installer pins OpenSearch **2.19.6**, the version the loader is tested against. What it does
depends on what the host has:

| Installed | What the installer does |
| --- | --- |
| 2.19.6 | nothing, and holds it |
| an older 2.x, such as the 2.19.5 the servers run | upgrades it to 2.19.6, which restarts OpenSearch |
| a newer 2.x | stops: OpenSearch cannot go back |
| another major version, such as 3.x | stops: that upgrade cannot be undone, and is not the installer's to make |

A host that is upgraded restarts OpenSearch, and the API's protein search pauses while it does:
take the host out of the pool first.

The old guide installed from the 3.x repository, so check what the host runs. OpenSearch cannot
read data a newer version wrote, so going down a major version means loading everything again.
The pin is `OPENSEARCH_VERSION` in `.deploy/opensearch/version.sh`; the OpenSearch suite
(`tests/run-tests.sh opensearch`) runs the loader against it, so a change there is tested before
a host installs it.

## 2. The security plugin

The old guide deleted `/usr/share/opensearch/plugins/opensearch-security`. The installer instead
writes `plugins.security.disabled: true` into `opensearch.yml`, and OpenSearch refuses to start with
a setting of a plugin that is not there. If step 0 found no security plugin, put the package's
files back first, at the version installed:

```bash
sudo env OPENSEARCH_INITIAL_ADMIN_PASSWORD="$(head -c 32 /dev/urandom | base64)" \
    apt-get install --reinstall opensearch="$(dpkg-query -W -f='${Version}' opensearch)"
```

The package refuses to configure without an initial admin password while the security plugin is
there. Nobody uses it: the installer turns the plugin off.

## 3. Run the installer

As root, from a fresh clone of this repository, as in
[Setting up a database host](Setting-up-a-database-host#1-run-the-installer), with two things to get
right:

* **The heap.** The installer reads the heap from `/etc/opensearch/jvm.options.d/heap.options`
  only. The `-Xms`/`-Xmx` the old guide put in `jvm.options` are not read, and the file it writes
  overrides them: without `--heap`, the host goes to the 4g default. Pass the heap you mean, and
  keep it low on a host that also serves the API, which needs that memory.
* **The data and logs** stay where `opensearch.yml` says, so a host with its data on another volume
  keeps it there. The installer keeps the configuration it replaces as `opensearch.yml.dist`.

```bash
sudo .deploy/opensearch/install.sh --heap 8g --output-dir /mnt/data
```

A change to the configuration or the heap restarts OpenSearch, which the API's protein search
notices for as long as that takes.

## 4. Move the settings

An old `.deploy/deploy.conf` in a clone holds this host's settings. Carry what it sets into
`/opt/unipept-database/etc/deploy.conf`, as root, and remove the old file: a clone's own
`deploy.conf` wins over the installed one for the scripts run from that clone, and two sets of
settings drift apart.

A server also needs a key to clone with, as in
[Setting up a database host](Setting-up-a-database-host#3-a-server-a-key-to-clone-with).

## 5. The database it serves

The scripts manage releases in `${OUTPUT_DIR}/uniprot-<version>/`, one per release, with the files
the API reads in `suffix-array/` and the table the proteins are loaded from in
`tables/uniprot_entries.tsv.lz4`. Check what the API serves now, as `unipept`:

```bash
/opt/unipept-database/bin/verify.sh --index-dir "$(sed -n 's/^INDEX_LOCATION=//p' /opt/unipept-api/etc/unipept-api.env)"
```

A database elsewhere, or under another name, keeps serving, but the scripts do not see it, and
`prune.sh` refuses to remove anything on a host whose `INDEX_LOCATION` names no
`uniprot-<version>`. It goes once the host has moved to a release the scripts put in place.

## 6. The first switch

Until now `uniprot_entries` is an index of its own. The first time a release is activated on the
host, as in
[Releasing a new database](Releasing-a-new-database#3-switch-the-api-to-it), `activate.sh` turns it
into an alias:

1. it marks the old index as loaded to the end, since the API was serving it;
2. keeps it as `uniprot_entries-legacy`, by a clone that shares its files, so it costs little disk
   and the first switch has something to go back to;
3. removes the old index and adds the alias, in one request, so the API never finds the name
   missing.

**Check it:**

```bash
curl -s 'localhost:9200/_cat/aliases/uniprot_entries?h=index'                        # the new release
curl -s 'localhost:9200/_cat/indices/uniprot_entries*?v&h=index,status,store.size'   # legacy, closed
```

A first switch that stopped part way is carried on from by running it again. Going back to what
the host served before is activating the legacy index:

```bash
/opt/unipept-database/opensearch/activate.sh --index-name uniprot_entries-legacy
```

`store.size` above is what each release kept on the host costs; it is what to size
`prune.sh --keep` by.
