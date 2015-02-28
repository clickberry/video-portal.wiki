# Cassandra Cluster Installation
Source: http://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-nodejs-running-cassandra/

## Windows Azure configuration

### Create virtual network:
```
CassandraNetwork
```

### Create VMs in separate cloud services:

OS: `Ubuntu`

Network: `CassandraNetwork`

Virtual machines: 
* clickstats1.cloudapp.net (*\<private_ip1\>*, *\<public_ip1\>*), 
* clickstats2.cloudapp.net (*\<private_ip2\>*, *\<public_ip2\>*), 
* clickstats3.cloudapp.net (*\<private_ip3\>*, *\<public_ip3\>*)

### Configure firewall rules for each VM:
```
TCP 9160 for Thrift protocol (CQL Shell, CLI Utility)
TCP 9042 for native drivers (e.g. C-Sharp driver)
TCP 7000 for inter-node communication
TCP 7199 for JMX (cluster configuration)
```

## VMs configuration:
### Attach data disks for VMs (via Azure Management Portal) and mount them:
```
sudo fdisk /dev/sdc
n
p
1
<enter>
<enter>
p
w
sudo mkfs -t ext4 /dev/sdc1
sudo mkdir /mnt/datadrive
sudo mount /dev/sdc1 /mnt/datadrive
echo '/dev/sdc1 /mnt/datadrive ext4 defaults,noatime,nodiratime 0 0' | sudo tee /etc/fstab
sudo e2label /dev/sdc1 /mnt/datadrive
```

### Install Java:
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

### Install Cassandra:
http://www.datastax.com/documentation/cassandra/2.0/cassandra/install/installDeb_t.html
```
echo "deb http://debian.datastax.com/community stable main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
curl -L http://debian.datastax.com/debian/repo_key | sudo apt-key add -
sudo apt-get update
sudo apt-get install dsc20
sudo service cassandra stop
```

### Create data directories:
```
sudo mkdir -p /mnt/datadrive/lib/cassandra
sudo chown -R cassandra:cassandra /mnt/datadrive/lib/cassandra
sudo mkdir -p /var/lib/cassandra
sudo chown -R cassandra:cassandra /var/lib/cassandra
sudo mkdir -p /var/log/cassandra
sudo chown -R cassandra:cassandra /var/log/cassandra
```

### Configure Cassandra:
```
cd /etc/cassandra
sudo nano cassandra.yaml
```

**define cluster name (could not be changed after start):**
```
cluster_name: 'Clickberry Stats'
```

**define data directory (RAID0 or SSD drive separated from commit log drive):**
```
data_file_directories: /mnt/datadrive/lib/cassandra/data
```

**define seeds (most reliable nodes to discover cassandra ring):**
```
seeds: <public_ip1>,<public_ip2>
```

**bind cassandra to private network ip addess for inter-node communication (empty string):**
```
listen_address: 
```

**Ip for broadcasting to other nodes:**
```
broadcast_address: <public_ip1>/<public_ip2>/<public_ip3>
```

**Ip for communication with clients (native and CQL):**
```
rpc_address: 0.0.0.0
```

**server type (half sync - half async)**
```
rpc_server_type: hsha
```

### Restart Cassandra on each node:
```
sudo rm -rf /mnt/datadrive/lib/cassandra/data/system/*
sudo service cassandra start
```

### Validate cluster installation:
```
nodetool status
nodetool info
```

### validate cluster performance:
```
cassandra-stress [-d ip1,ip2,ip3] [--operation INSERT|READ] [--consistency-level ONE|ALL|QUORUM]
```