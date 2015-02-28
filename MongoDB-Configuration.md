MongoDB in the Azure cloud environment may be installed by using following ways.

# Single Instance
Download [Windows Azure CLI](https://github.com/WindowsAzure/azure-sdk-tools-xplat).

Create affinity group if not exists:
```
azure account affinity-group create -l "West Europe" -d "Test Web Services" Netherlands
```

Create storages:
```
azure storage account create -a Netherlands -d "Disks for test MongoDB" --disable-geoReplication clickmongotest
```

Create Virtual Network:
```
azure network vnet create --subnet-name VMs --affinity-group Netherlands MongoTestNetwork
```

To create ssh key-based VM we should use "From Gallery" option and use public key. Key could be generated like that:
```
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout mongo.key -out mongo.pem
```

Create instance attach drives & endpoints:
```
azure vm create --blob-url http://clickmongotest.blob.core.windows.net/vhds/clickmongo-node.vhd --vm-size Basic_A3 --vm-name clickmongotest --ssh 22001 --ssh-cert ./mongo.pem --no-ssh-password --virtual-network-name MongoTestNetwork --subnet-names VMs clickmongotest 5112500ae3b842c8b9c604889f8753c3__OpenLogic-CentOS-65-20140926 mongouser
azure vm disk attach-new clickmongotest 500 https://clickmongotest.blob.core.windows.net/vhds/clickmongotest-data1.vhd
azure vm disk attach-new clickmongotest 500 https://clickmongotest.blob.core.windows.net/vhds/clickmongotest-data2.vhd
azure vm disk attach-new clickmongotest 500 https://clickmongotest.blob.core.windows.net/vhds/clickmongotest-data3.vhd
azure vm disk attach-new clickmongotest 500 https://clickmongotest.blob.core.windows.net/vhds/clickmongotest-data4.vhd
azure vm endpoint create -n MongoDB clickmongotest 27017 27017
```

Connect to VM by using git bash:
```
ssh -i ./mongo.key mongouser@clickmongotest.cloudapp.net -p 22001
```

Connect to VM by using [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)

Update packages & Install mongodb:
```
cat > ./mongodb.repo << "YUM10GEN"
[mongodb]
name=MongoDB Repository
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64/
gpgcheck=0
enabled=1
YUM10GEN
  
sudo mv mongodb.repo /etc/yum.repos.d/
sudo yum install -y mongodb-org
```

Format & mount created data disk:
```
sudo lvmdiskscan
sudo vgcreate datadrive /dev/sdc /dev/sdd /dev/sde /dev/sdf
sudo lvcreate -l 100%FREE datadrive -n mongodata -I 64 -i 4
sudo mkfs -t ext4 -E lazy_itable_init=1 /dev/datadrive/mongodata
sudo mkdir /mnt/datadrive
sudo mount /dev/datadrive/mongodata /mnt/datadrive
sudo sh -c "echo '/dev/datadrive/mongodata /mnt/datadrive ext4 defaults,noatime,nodiratime 0 0' >> /etc/fstab"
sudo e2label /dev/datadrive/mongodata /mnt/datadrive
sudo mkdir -p /mnt/datadrive/data
sudo chown -R mongod /mnt/datadrive/
```

Connect to mongod after few minutes (db starts):
```
sudo service mongod restart
mongo
```

Add mongo administrator & add user to "clickberry" database:
```
use admin
db.createUser( { user: "clusterMonitor", pwd: "{cluster-monitor-pwd}", roles: [ { role: "clusterMonitor", db: "admin" } ] } )
db.createUser({ user: "userAdmin", pwd: "{user-admin-pwd}", roles: ["userAdminAnyDatabase"]})
db.auth("userAdmin", "{user-admin-pwd}")
db.createUser({user: "backup", pwd: "{backup-pwd}", roles: [
  { db: "admin", role: "backup" },
  { db: "admin", role: "restore" }
]})
use clickberry
db.createUser({user: "user", pwd: "{user-pwd}", roles: [
  { db: "clickberry", role: "readWrite" }
]})
db.createUser({user: "admin", pwd: "{admin-pwd}", roles: [
  { db: "clickberry", role: "readWrite" },
  { db: "clickberry", role: "dbAdmin" }
]})
```

Edit mongodb config:
```
cat /etc/mongod.conf \
 | sed -e 's/dbpath=.*/dbpath=\/mnt\/datadrive\/data/' \
 | sed -e 's/bind_ip=.*/bind_ip=0.0.0.0/' \
 | sed -e 's/#auth=.*/auth=true/' \
 > mongod.conf
sudo cp -f mongod.conf /etc/mongod.conf
```

Restart mongodb daemon:
```
sudo service mongod restart
```

As result connection string looks as following:
```
mongodb://user:{user-pwd}@clickmongotest.cloudapp.net/clickberry
```

# Replica Set with Primary, Secondary and Arbiter
References:
* [http://docs.mongodb.org/manual/replication/](http://docs.mongodb.org/manual/replication/)
* [http://docs.mongodb.org/ecosystem/tutorial/install-mongodb-on-linux-in-azure/](http://docs.mongodb.org/ecosystem/tutorial/install-mongodb-on-linux-in-azure/)

Production deployment of mongodb should use replication to improve data availability.
![](../blob/master/wiki/images/replica-set-primary-with-secondary-and-arbiter.png?raw=true)