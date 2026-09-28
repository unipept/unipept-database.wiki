The Unipept API loads most of what it serves into memory itself. The protein metadata is too large
for that, and is kept in an OpenSearch instance on the same host, which the API queries.

OpenSearch is installed and configured by `.deploy/opensearch/install.sh`, as part of
[Setting up a database host](Setting-up-a-database-host). Nothing about it is done by hand.

# What the installer sets up

* **The version.** OpenSearch **2.19.6**, from OpenSearch's apt repository for its major version,
  held there so an unrelated `apt-get upgrade` cannot move the host onto a release nothing has been
  tested against. The pin is `OPENSEARCH_VERSION` in `.deploy/opensearch/version.sh`, and the
  OpenSearch suite (`tests/run-tests.sh opensearch`) runs the loader against that version.
* **One node, local only.** `discovery.type: single-node`, bound to `127.0.0.1:9200`, with the
  security plugin off. The loader and the API both expect no authentication, which is only safe
  while nothing outside the host can reach the instance: change `--bind` only together with turning
  the security plugin back on.
* **No replicas.** A single node has nowhere to put one, and an index that asks for one keeps the
  cluster yellow. The installer makes zero the default for every index, and removes the replicas of
  those already there. The query insights plugin's exporter to a local index is off, since it would
  otherwise create its `top_queries-*` indices with a replica.
* **Data and logs where they are.** It keeps the `path.data` and `path.logs` the existing
  configuration names, so data on another volume stays there. `--data-dir` and `--log-dir` point it
  elsewhere; they do not move what is already there.
* **The heap.** 4g unless `--heap` says otherwise, and on a later run, what the host already has.
  It is low on purpose: the API on the same host keeps its index in memory, and sizes that against
  the memory it can see.

Run it again after changing a setting. A run that changes nothing restarts nothing.

```bash
sudo .deploy/opensearch/install.sh --heap 8g
curl -s localhost:9200                          # "number" : "2.19.6"
curl -s 'localhost:9200/_cluster/health?pretty'  # "status" : "green"
```

# Keeping it patched

Raise the pin to a newer release of the same major version, let the OpenSearch suite run against
it, and run the installer again on each host. It upgrades an older release of the same major
version to the pin and restarts OpenSearch, so take the host out of the pool first. It refuses to go
back to an older release, which OpenSearch cannot do, and to move to another major version, which
cannot be undone and is a step of its own: 2.x is maintained until OpenSearch 4.0 is released.

# What is in it

One index per UniProtKB release, `uniprot_entries-<version>`, and the alias `uniprot_entries`,
which the API queries and which points at one of them. Loading and switching are described in
[Build and import proteins into OpenSearch](Build-and-import-proteins-into-OpenSearch).

A host still set up by the old manual steps is moved with
[Migrating a host to the new deploy](Migrating-a-host-to-the-new-deploy).
