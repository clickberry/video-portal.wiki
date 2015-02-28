# Overview
Cassandra in the Azure cloud environment may be installed by using following steps.

http://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-nodejs-running-cassandra/

![](https://wacomdpsstablestorage.blob.core.windows.net/articlesmedia/uacom.azurewebsites.net/en-us/documentation/articles/virtual-machines-linux-nodejs-running-cassandra/20140529092832/cassandra-linux1.png)

**Username:** `casuser`

Download [Windows Azure CLI.](https://github.com/WindowsAzure/azure-sdk-tools-xplat)

# Development / Testing

Use following steps to configure development or testing environment.

Create affinity group (if not exists):
```
azure account affinity-group create -l "West Europe" -d "Test Web Services" Netherlands
```

Create storages:
```
azure storage account create -a Netherlands -d "Disks for Test Cassandra" --disable-geoReplication clickcastest
```

Create Virtual Network:
```
azure network vnet create --subnet-name VMs --location "West US" CassandraTestNetwork
```

To create ssh key-based VM we should use "From Gallery" option and use public key. Key could be generated like that:
```
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout cassandra.key -out cassandra.pem
```

## Create & Configure Cassandra Nodes for Testing

Create **first Cassandra node**, attach drives & endpoints:
```
azure vm create --affinity-group Netherlands --blob-url http://clickcastest.blob.core.windows.net/vhds/clickcastest1.vhd --vm-size medium --vm-name clickcastest1 --ssh 22001 --ssh-cert ./cassandra.pem --no-ssh-password --virtual-network-name CassandraTestNetwork --subnet-names VMs clickcastest1 5112500ae3b842c8b9c604889f8753c3__OpenLogic-CentOS-65-20140606 casuser
azure vm disk attach-new clickcastest1 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest1-data1.vhd
azure vm disk attach-new clickcastest1 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest1-data2.vhd
azure vm disk attach-new clickcastest1 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest1-data3.vhd
azure vm disk attach-new clickcastest1 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest1-data4.vhd
azure vm endpoint create -n Thift clickcastest1 9160 9160
azure vm endpoint create -n CQL clickcastest1 9042 9042
```

Create **second Cassandra node**, attach drives & endpoints:
```
azure vm create --affinity-group Netherlands --blob-url http://clickcastest.blob.core.windows.net/vhds/clickcastest2.vhd --vm-size medium --vm-name clickcastest2 --ssh 22002 --ssh-cert ./cassandra.pem --no-ssh-password --virtual-network-name CassandraTestNetwork --subnet-names VMs clickcastest2 5112500ae3b842c8b9c604889f8753c3__OpenLogic-CentOS-65-20140606 casuser
azure vm disk attach-new clickcastest2 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest2-data1.vhd
azure vm disk attach-new clickcastest2 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest2-data2.vhd
azure vm disk attach-new clickcastest2 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest2-data3.vhd
azure vm disk attach-new clickcastest2 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest2-data4.vhd
azure vm endpoint create -n Thift clickcastest2 9160 9160
azure vm endpoint create -n CQL clickcastest2 9042 9042
```

Create **third Cassandra node**, attach drives & endpoints:
```
azure vm create --affinity-group Netherlands --blob-url http://clickcastest.blob.core.windows.net/vhds/clickcastest3.vhd --vm-size medium --vm-name clickcastest3 --ssh 22003 --ssh-cert ./cassandra.pem --no-ssh-password --virtual-network-name CassandraTestNetwork --subnet-names VMs clickcastest3 5112500ae3b842c8b9c604889f8753c3__OpenLogic-CentOS-65-20140606 casuser
azure vm disk attach-new clickcastest3 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest3-data1.vhd
azure vm disk attach-new clickcastest3 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest3-data2.vhd
azure vm disk attach-new clickcastest3 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest3-data3.vhd
azure vm disk attach-new clickcastest3 500 https://clickcastest.blob.core.windows.net/vhds/clickcastest3-data4.vhd
azure vm endpoint create -n Thift clickcastest3 9160 9160
azure vm endpoint create -n CQL clickcastest3 9042 9042
```

## Install Cassandra on each Node

Run installation script:
```
wget -O cassandra-install.sh http://clickci.blob.core.windows.net/distr/install-cassandra.sh && chmod a+x cassandra-install.sh
sudo sh cassandra-install.sh
```

Run on shell of the **first node** after cluster initialization
```
cqlsh -u cassandra -p cassandra
```

Configure auth replication & create a new superuser:
```
ALTER KEYSPACE system_auth WITH REPLICATION =  {'class' : 'SimpleStrategy', 'replication_factor' : 3};
CREATE USER casadmin WITH PASSWORD '%password%' SUPERUSER;
exit
```

Reconnect:
```
cqlsh -u casadmin -p %password%
```

Drop default superadmin:
```
DROP USER cassandra;
```

# Production
To configure production environment use following steps

Create affinity group if not exists:
```
azure account affinity-group create -l "West US" -d "Production Web Services" California
```

Create storages:
```
azure storage account create -a California -d "Disks for Cassandra" --disable-geoReplication clickcas
```

Create Virtual Network:
```
azure network vnet create --subnet-name VMs --location "West US" CassandraNetwork
```

To create ssh key-based VM we should use "From Gallery" option and use public key. Key could be generated like that:
```
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout cassandra.key -out cassandra.pem
```

## Create & Configure Cassandra Nodes for Production

Create **first Cassandra node**, attach drives & endpoints:

```
azure vm create --affinity-group California --blob-url http://clickcas.blob.core.windows.net/vhds/clickcas1.vhd --vm-size medium --vm-name clickcas1 --ssh 22001 --ssh-cert ./cassandra.pem --no-ssh-password --virtual-network-name CassandraNetwork --subnet-names VMs clickcas1 5112500ae3b842c8b9c604889f8753c3__OpenLogic-CentOS-65-20140606 casuser
azure vm disk attach-new clickcas1 500 https://clickcas.blob.core.windows.net/vhds/clickcas1-data1.vhd
azure vm disk attach-new clickcas1 500 https://clickcas.blob.core.windows.net/vhds/clickcas1-data2.vhd
azure vm disk attach-new clickcas1 500 https://clickcas.blob.core.windows.net/vhds/clickcas1-data3.vhd
azure vm disk attach-new clickcas1 500 https://clickcas.blob.core.windows.net/vhds/clickcas1-data4.vhd
azure vm endpoint create -n Thift clickcas1 9160 9160
azure vm endpoint create -n CQL clickcas1 9042 9042
```

Create **second Cassandra node**, attach drives & endpoints:

```
azure vm create --affinity-group California --blob-url http://clickcas.blob.core.windows.net/vhds/clickcas2.vhd --vm-size medium --vm-name clickcas2 --ssh 22002 --ssh-cert ./cassandra.pem --no-ssh-password --virtual-network-name CassandraNetwork --subnet-names VMs clickcas2 5112500ae3b842c8b9c604889f8753c3__OpenLogic-CentOS-65-20140606 casuser
azure vm disk attach-new clickcas2 500 https://clickcas.blob.core.windows.net/vhds/clickcas2-data1.vhd
azure vm disk attach-new clickcas2 500 https://clickcas.blob.core.windows.net/vhds/clickcas2-data2.vhd
azure vm disk attach-new clickcas2 500 https://clickcas.blob.core.windows.net/vhds/clickcas2-data3.vhd
azure vm disk attach-new clickcas2 500 https://clickcas.blob.core.windows.net/vhds/clickcas2-data4.vhd
azure vm endpoint create -n Thift clickcas2 9160 9160
azure vm endpoint create -n CQL clickcas2 9042 9042
```

Create **third Cassandra node**, attach drives & endpoints:

```
azure vm create --affinity-group California --blob-url http://clickcas.blob.core.windows.net/vhds/clickcas3.vhd --vm-size medium --vm-name clickcas3 --ssh 22003 --ssh-cert ./cassandra.pem --no-ssh-password --virtual-network-name CassandraNetwork --subnet-names VMs clickcas3 5112500ae3b842c8b9c604889f8753c3__OpenLogic-CentOS-65-20140606 casuser
azure vm disk attach-new clickcas3 500 https://clickcas.blob.core.windows.net/vhds/clickcas3-data1.vhd
azure vm disk attach-new clickcas3 500 https://clickcas.blob.core.windows.net/vhds/clickcas3-data2.vhd
azure vm disk attach-new clickcas3 500 https://clickcas.blob.core.windows.net/vhds/clickcas3-data3.vhd
azure vm disk attach-new clickcas3 500 https://clickcas.blob.core.windows.net/vhds/clickcas3-data4.vhd
azure vm endpoint create -n Thift clickcas3 9160 9160
azure vm endpoint create -n CQL clickcas3 9042 9042
```

## Install Cassandra on each Node
Run installation script:
```
wget -O cassandra-install.sh http://clickci.blob.core.windows.net/distr/install-cassandra.sh && chmod a+x cassandra-install.sh
sudo sh cassandra-install.sh
```

Run on shell of the **first node** after cluster initialization:
```
cqlsh -u cassandra -p cassandra
```

Configure auth replication & create a new superuser:
```
ALTER KEYSPACE system_auth WITH REPLICATION =  {'class' : 'SimpleStrategy', 'replication_factor' : 3};
CREATE USER casadmin WITH PASSWORD '%password%' SUPERUSER;
exit
```

Reconnect:
```
cqlsh -u casadmin -p %password%
```

Drop default superadmin:
```
DROP USER cassandra;
```