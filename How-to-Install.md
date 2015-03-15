This page provides detailed documentation for the Portal installation process.

* [Configure Third-Party Services](#configure-third-party-services)
* [Install Dependencies](#install-dependencies)
* [Clone Repository](#clone-repository)
* [Open Solution](#open-solution)
* [Configure Settings](#configure-settings)
* [Build & Publish](#build--publish)

# Configure Third-Party Services
To install Clickberry Portal you should create accounts and proper configure third-party services used by the Portal.

## Microsoft Azure
Go to [official website](http://azure.microsoft.com/) and create an account. You can even try it for free.

Configure Azure account:
* Create [Azure ACS](Azure ACS) service for authentication.
* Create [Azure CDN](Azure CDN) service for static files quick delivery.
* Create [Azure Storage](Azure Storages) for storing binary files such as videos and images.
* Create [Azure Cloud Services](Azure Cloud Services) for Portal hosting, configure custom domain name if required and install *SSL* certificate for *https* support.
* Create Virtual Machine with Ubuntu and install [MongoDB](MongoDB-Configuration).
* Create 3 Virtual Machines in one subnet with Ubuntu and [install Cassandra](Cassandra-Cluster-Installation-on-Windows-Azure-from-Scratch) for each one.

## SendGrid
Create [SendGrid](SendGrid) account to send emails.

# Install Dependencies
Some additional software should be installed to build Portal.

* Your local machine should run Microsoft Windows.
* [Install Git](http://msysgit.github.com/) to clone Clickberry Portal repository to local machine.

# Clone Repository
Clone Portal [public repository](https://github.com/clickberry/video-portal) to your local machine using Git.

![Github](../blob/master/wiki/images/how-to-install/github.png?raw=true)

![Git Clone](../blob/master/wiki/images/how-to-install/clone.png?raw=true)

# Open Solution
Open Clickberry Portal solution file
* Open Visual Studio with **Administrator Rights**
* Open solution by navigating to /Source/ClickBerryPortal.sln
* Download Azure SDK if required.

![Git Clone](../blob/master/wiki/images/how-to-install/open-solution.png?raw=true)

# Configure Settings
Configure Project Settings for each of cloud Projects:
* PortalWeb
* Portal.BackEnd.WorkerRole
* MiddleEnd.Api

## PortalWeb
Its a front-end cloud project. See [Front-end](Portal-Settings#front-end) settings description for details and examples.

![Front-end settings](../blob/master/wiki/images/how-to-install/front-end-settings.png?raw=true)

Mandatory Settings
* `PortalUri` - public portal URI (your custom domain name bounded to PortalWeb Front-end cloud service).
* `MongoConnectionString` - connection string for MongoDB database to store primary portal data.
* `CassandraNodes` - cassandra nodes host addresses separated by comma for statistics data.
* `CassandraPrivateAddresses` - private IP addresses for cassandra nodes (should belong to one subnet).
* `CassandraUsername` - cassandra user name.
* `CassandraPassword` - cassandra password.
* `TwitterConsumerKey` - twitter app key.
* `TwitterConsumerSecret` - twitter app secret.
* `AcsNamespace` - ACS namespace.
* `FacebookApplicationId` - facebook app id.
* `FacebookApplicationSecret` - facebook app secret.
* `VkApplicationId` - vk app id.
* `VkApplicationSecret` - vk app secret.
* `OkApplicationId` - odnoklassniki app id.
* `OkApplicationSecret` - odnoklassniki app secret.
* `EmailAddressAlerts` - email for alert notifications.
* `EmailAddressInfo` - email for info notifications.
* `EmailAddressSupport` - email for support messages.
* `EmailAddressErrors` - email for portal errors.
* `EmailAddressAbuse` - email for abuse reports.
* `SocialNetwork` - JSON object mapping social network with proper login URL (from ACS).
* `MailSettings` - Sengrid account settings.
* `GoogleAnalyticsId` - Google Analytics counter id.

## Portal.BackEnd.WorkerRole
Its a back-end cloud project for video encoding. See [Back-end](Portal-Settings#back-end) settings description for details and examples.

![Back-end settings](../blob/master/wiki/images/how-to-install/back-end-settings.png?raw=true)

Mandatory Settings
* `BearerToken` - secret key to securely communicate with Middle-end.
* `BaseUrl` - Middle-end public url.
* `PortalUri` - public portal URI (your custom domain name bounded to PortalWeb Front-end cloud service).
* `MailSettings` - Sengrid account settings.
* `MongoConnectionString` - connection string for MongoDB database to store primary portal data.
* `EmailAddressAlerts` - email for alert notifications.
* `EmailAddressErrors` - email for portal errors.

## MiddleEnd.Api
Its a middle-end cloud project for video encoding process coordination. See [Middle-end](Portal-Settings#middle-end) settings description for details and examples.

![Middle-end settings](../blob/master/wiki/images/how-to-install/middle-end-settings.png?raw=true)

Mandatory Settings
* `BearerToken` - secret key to securely communicate with Back-end (value must be identical to Back-end value).
* `PortalUri` - public portal URI (your custom domain name bounded to PortalWeb Front-end cloud service).
* `MailSettings` - Sengrid account settings.
* `MongoConnectionString` - connection string for MongoDB database to store primary portal data.
* `EmailAddressAlerts` - email for alert notifications.
* `EmailAddressErrors` - email for portal errors.
* `DefaultAdministrator` - default administrator account for portal in `email;password` format.

# Build & Publish
Build solution and publish to Microsoft Azure.

## Build
Right-click on the solution at the top and select **Build Solution** item.

![Build solution](../blob/master/wiki/images/how-to-install/build-solution.png?raw=true)

## Publish

* Right-click on the cloud solution project at the bottom and select **Publish** item.

![Publish solution](../blob/master/wiki/images/how-to-install/publish-solution.png?raw=true)

* Sign-in to the Azure Account

![Sign-in](../blob/master/wiki/images/how-to-install/sign-in.png?raw=true)

* Select Azure Cloud Service

![Select cloud service](../blob/master/wiki/images/how-to-install/select-cloud-service.png?raw=true)

* Got to *Advanced* tab and Select Storage Account

![Select storage account](../blob/master/wiki/images/how-to-install/select-storage-account.png?raw=true)

* Click *Next*, review your settings and click *Publish*
