# Cassandra Cluster Installation
Source: http://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-nodejs-running-cassandra/

## Windows Azure configuration
**Create virtual network:** CassandraNetwork

**Create VMs in separate cloud services:**

OS: Ubuntu

Network: CassandraNetwork

Virtual machines: clickstats1.cloudapp.net (<private_ip1>, <public_ip1>), clickstats2.cloudapp.net (<private_ip2>, <public_ip2>), clickstats3.cloudapp.net (<private_ip3>, <public_ip3>)

**Configure firewall rules for each VM:**
```
TCP 9160 for Thrift protocol (CQL Shell, CLI Utility)
TCP 9042 for native drivers (e.g. C-Sharp driver)
TCP 7000 for inter-node communication
TCP 7199 for JMX (cluster configuration)
```