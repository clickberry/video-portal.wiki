# Overview
Cassandra in the Azure cloud environment may be installed by using following steps.

# Create Instances
http://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-nodejs-running-cassandra/

![](https://wacomdpsstablestorage.blob.core.windows.net/articlesmedia/uacom.azurewebsites.net/en-us/documentation/articles/virtual-machines-linux-nodejs-running-cassandra/20140529092832/cassandra-linux1.png)

**Username:** casuser

Download [Windows Azure CLI.](https://github.com/WindowsAzure/azure-sdk-tools-xplat)

## Development / Testing
**Create affinity group if not exists:**
`
azure account affinity-group create -l "West Europe" -d "Test Web Services" Netherlands
`

