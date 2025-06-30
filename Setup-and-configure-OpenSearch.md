Most information for the Unipept API is loaded into memory by the executable itself.
However, the protein metadata is too large to comfortably fit into memory and is therefor stored in an OpenSearch instance that's automatically accessed by the Unipept API.
This guide explains how OpenSearch can be installed and configured.

# Installing OpenSearch on a Ubuntu server
First, you need to install OpenSearch through the apt repository on the server.
This guide is based on the official installation guide, but slightly tweaked to allow for local access without password (this is safe since the server cannot be accessed from the outside), and to move all data files to a different drive.

**Install dependencies**
```sh
sudo apt-get update && sudo apt-get -y install lsb-release ca-certificates curl gnupg2
```

**Import the public GPG key**
```sh
curl -o- https://artifacts.opensearch.org/publickeys/opensearch-release.pgp | sudo gpg --dearmor --batch --yes -o /usr/share/keyrings/opensearch-release-keyring
```

**Create APT repository**
```sh
echo "deb [signed-by=/usr/share/keyrings/opensearch-release-keyring] https://artifacts.opensearch.org/releases/bundle/opensearch/3.x/apt stable main" | sudo tee /etc/apt/sources.list.d/opensearch-3.x.list
```

**Install OpenSearch**

You will probably see an error that the root password has not been set, and that OpenSearch cannot be started because of that.
This error can be ignored and will be fixed later.

```sh
sudo apt-get update
sudo apt-get install -y opensearch
```

**Remove the security plugin (which disables the required admin password)**
```sh
sudo rm -rf /usr/share/opensearch/plugins/opensearch-security
```

**Start OpenSearch**
```sh
sudo systemctl start opensearch
```

**Make sure that OpenSearch automatically starts with the server**
```sh
sudo systemctl enable opensearch
```

**Test OpenSearch to see if it's running correctly**
```sh
curl -X GET http://localhost:9200
```

This should return something like this if OpenSearch is running correctly:

```
{
  "name" : "snowball",
  "cluster_name" : "opensearch",
  "cluster_uuid" : "7T2vRFIQSX-ebxXYq76Rhw",
  "version" : {
    "distribution" : "opensearch",
    "number" : "3.1.0",
    "build_type" : "deb",
    "build_hash" : "8ff7c6ee924a49f0f59f80a6e1c73073c8904214",
    "build_date" : "2025-06-21T08:05:38.757936053Z",
    "build_snapshot" : false,
    "lucene_version" : "10.2.1",
    "minimum_wire_compatibility_version" : "2.19.0",
    "minimum_index_compatibility_version" : "2.0.0"
  },
  "tagline" : "The OpenSearch Project: https://opensearch.org/"
}
```

# Moving data to another drive
In the case of Unipept, it is typically required to change the default data location of OpenSearch (since our servers have a small boot drive, but a large data drive).
This section of the guide explains how OpenSearch can be configured to use another drive for its data storage.

**Temporary stop OpenSearch**
```sh
sudo systemctl stop opensearch
```

**Make a new data directory on another drive (`/mnt/ssd` in this case)**
```sh
sudo mkdir -p /mnt/ssd/opensearch-data
```

**Set permissions for the new data dir**
```sh
sudo chown opensearch:opensearch /mnt/ssd/opensearch-data
```

**Move data from the old location to the new one**
```sh
sudo rsync -av /var/lib/opensearch/ /mnt/ssd/opensearch-data/
```

**The old data can be removed now**
```sh
sudo rm -rf /var/lib/opensearch
```

**Set file permissions for new data dir**
```sh
sudo chmod 750 /mnt/ssd/opensearch-data
```

**Configure OpenSearch for new data dir**

Open the configuration file.

```sh
sudo nano /etc/opensearch/opensearch.yml
```

Update this file by changing the following values:

```
path.data: /mnt/ssd/opensearch-data
```

**Start OpenSearch again**
```sh
sudo systemctl start opensearch
```

# Configuring the memory limit of OpenSearch
By default, OpenSearch is configured to only use a maximum of 1GiB of memory during its operation.
However, in our use case, this is far too low.
In this section, we explain how the memory limit of OpenSearch can be increased.

**Open the `jvm.options` configuration file**
```sh
sudo nano /etc/opensearch/jvm.options
```

**Update the memory config values**

Change the value for `-Xms1g` and `Xmx1g` to something higher (40GiB in this case).

```sh
-Xms40g
-Xmx40g
```

**Restart OpenSearch**
```sh
sudo systemctl restart opensearch
```