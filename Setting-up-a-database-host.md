# Setting up a database host

Once per host, before it holds its first database: the build host and every API server alike. A
host that already serves from the old manual setup is moved with
[Migrating a host to the new deploy](Migrating-a-host-to-the-new-deploy) instead.

After this, nothing on the host needs root: every script runs as `unipept`.

## Before you start

* Ubuntu 24.04, with apt and systemd: the installer installs through apt and starts through
  systemd.
* A volume for the databases, `/mnt/data` unless you choose another. A build needs about a
  terabyte on it; a host that only clones needs room for the releases it keeps.
* On an API server, the API itself is set up with its own installer, see
  [Setting up an API server](https://github.com/unipept/unipept-api/wiki/Setting-up-an-API-server).
  Both create the `unipept` user the same way, in either order.

## 1. Run the installer

As root, from a clone of this repository:

```bash
git clone https://github.com/unipept/unipept-database.git
cd unipept-database
sudo .deploy/opensearch/install.sh --heap 8g --output-dir /mnt/data
```

This is the only step that needs root. It:

* creates the `unipept` user, or gives an existing one a login shell, which `clone.sh` needs to run
  commands over ssh;
* installs the tools the scripts run through apt, only those missing: git, cmake, a C toolchain,
  lz4, pv, pigz, gawk, unzip, uuid-runtime, libxml2-utils, curl, python3 with requests, and the
  ssh client;
* creates the output directory owned by `unipept`, and hands over databases a run as root left
  there; nothing else in it changes owner;
* installs the scripts a host runs in `/opt/unipept-database`, with `etc/deploy.conf` written from
  the example;
* installs OpenSearch 2.19.6 from its apt repository, or upgrades an older 2.x to it, holds it
  there so an unrelated upgrade cannot move it, configures one node on `127.0.0.1:9200` with the
  security plugin off, and starts it. Every index holds no replica, since a single node has nowhere
  to put one.

| Flag | Default |
| --- | --- |
| `--heap SIZE` | what the host already has, else `4g`. Deliberately low: the API on the same host needs the memory |
| `--output-dir DIR` | `/mnt/data` |
| `--data-dir DIR`, `--log-dir DIR` | what the existing OpenSearch configuration names, else the package's |
| `--bind ADDRESS`, `--port PORT` | `127.0.0.1`, `9200`. Change the address only together with turning the security plugin back on |
| `--user USER` | `unipept` |
| `--prefix DIR` | `/opt/unipept-database` |

It is safe to run again, and a run that changes nothing restarts nothing. It ends with what is left
to do, which is the rest of this page.

What it leaves:

```
/opt/unipept-database/
  bin/          clone.sh load.sh verify.sh prune.sh lib.sh
  opensearch/   activate.sh load.sh lib.sh bulk_load.py mappings/
  pipelines/lib/common.sh
  etc/deploy.conf
  INSTALLED     the commit the scripts came from, and when
```

A host takes a newer version of the scripts by running the installer again from a clone of that
version.

## 2. Say what the host decides

As root, edit `/opt/unipept-database/etc/deploy.conf`. It belongs to root and stays that way: the
installer reads it as root, and refuses one that anyone else can write.

It already holds `OUTPUT_DIR`. What else a host sets:

| Setting | For |
| --- | --- |
| `OUTPUT_DIR` | where the databases are, one `uniprot-<version>` per release |
| `LOCAL_SSH_KEY` | a server: the key its `clone.sh` reaches the build host with. Required to clone |
| `REMOTE_PORT`, `REMOTE_USER`, `REMOTE_OUTPUT_DIR` | a server: how it reaches the build host and where that keeps its databases. Defaults `4840`, `unipept`, `/mnt/data` |
| `OPENSEARCH_URL` | where `load.sh` and `prune.sh` find OpenSearch. Default `http://localhost:9200` |
| `OPENSEARCH_HEAP` | the heap the installer keeps, instead of passing `--heap` |
| `SCRATCH_DIR`, `DATABASE_SOURCES` | the build host: where the index is compiled, and `swissprot,trembl` or one of them |

A flag on the command line wins over this file, and the file over the scripts' defaults.

## 3. A server: a key to clone with

A server copies releases from the build host over ssh, as `unipept` on both. As `unipept` on the
server:

```bash
sudo -iu unipept
ssh-keygen -t ed25519 -f ~/.ssh/id_unipept -N ''
cat ~/.ssh/id_unipept.pub
```

Add that line to `~unipept/.ssh/authorized_keys` on the build host, and put the key in
`deploy.conf` (step 2) as `LOCAL_SSH_KEY=/home/unipept/.ssh/id_unipept`.

Connect once by hand, so the build host's key is known. `clone.sh` leaves host key checking on,
and run by `distribute.sh` there is nobody to answer ssh's question about an unknown host.

```bash
ssh -p 4840 -i ~/.ssh/id_unipept unipept@selma.ugent.be true
```

**Check it**, once the build host holds a database:

```bash
/opt/unipept-database/bin/clone.sh --check --remote-address selma.ugent.be
```

It copies nothing, and ends with `UniProtKB <version> can be cloned from selma.ugent.be.`

## 4. The build host: a clone to build from

`build.sh` builds from the source, so the build host keeps a clone of this repository, owned by
`unipept`, and a Rust toolchain from rustup. The repository pins the toolchain it needs.

```bash
sudo -iu unipept
git clone https://github.com/unipept/unipept-database.git ~/unipept-database
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

`build.sh` in that clone reads the same `/opt/unipept-database/etc/deploy.conf` as the installed
scripts, unless the clone has a `.deploy/deploy.conf` of its own. Keep it without one, so the host
has one set of settings.

The servers reach the build host over ssh on `REMOTE_PORT`, 4840 unless their `deploy.conf` says
otherwise.

## The machine that distributes

`distribute.sh` puts a release on every server. It runs from a clone of this repository, on any
machine that reaches the build host and every server over ssh, the build host itself included.

1. List the servers:

   ```bash
   cp .deploy/servers.conf.example .deploy/servers.conf
   ```

   One line per server, a name and a host, in the order they are handled. A third field names
   another install root, for a server whose scripts are not in `/opt/unipept-database`.
   `servers.conf` is not in the repository. This is the same list of servers as unipept-api's
   inventory, but a copy of its own.

2. Make sure this machine can log in to the build host and every server as `unipept` without a
   password. It logs in as `unipept`, or `--ssh-user`, and leaves the port and the key to
   `~/.ssh/config`, as unipept-api's rollout does:

   ```
   Host selma.ugent.be patty.ugent.be rick.ugent.be
       Port 4840
       IdentityFile ~/.ssh/id_unipept
   ```

   Connect to each once by hand, so their keys are known.

How each server then reaches the build host is its own connection, decided by its own
`deploy.conf` (step 3). `distribute.sh` checks that one too, before it touches any server.
