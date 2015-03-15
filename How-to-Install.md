This page provides detailed documentation for the Portal installation process.

* Configure Third-Party Services
* Install Dependencies
* Clone Repository
* Open Solution
* Configure Settings
* Build & Publish

# Configure Third-Party Services
To install Clickberry Portal you should create accounts and proper configure third-party services used by the Portal.

## Microsoft Azure
Go to [official website](http://azure.microsoft.com/) and create an account. You can even try it for free.

Configure Azure account:
* Create [Azure ACS](Azure ACS) service for authentication.
* Create [Azure CDN](Azure CDN) service for static files quick delivery.
* Create [Azure Storage](Azure Storages) for storing binary files such as videos and images.
* Create [Azure Cloud Services](Azure Cloud Services) for Portal hosting.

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