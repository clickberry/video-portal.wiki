# Overview
Current section contains definitions and example values for application settings for each of the Portal roles: Back-end, Middle-end, Front-end.

* [Common](#common)
* [Front-end](#front-end)
* [Middle-end](#middle-end)
* [Back-end](#back-end)

# Common
General settings for all the roles.

| Key | Values | Description | Example |
|:--|:--|:--|:--|
| DataConnectionString | [Azure Storage Connection String](http://msdn.microsoft.com/en-us/library/windowsazure/ee758697.aspx) | Defines address of the role persistence | DefaultEndpointsProtocol=https;AccountName={account};AccountKey={key} |
| DiagnosticsConnectionString | [Azure Storage Connection String](http://msdn.microsoft.com/en-us/library/windowsazure/ee758697.aspx) | Defines address of the role diagnostics | DefaultEndpointsProtocol=https;AccountName={account};AccountKey={key} |
| MongoConnectionString | Mongo Connection String | Defines mongofb connection string | mongodb://localhost/clickberry |
| PortalUri | [URI](http://en.wikipedia.org/wiki/Uniform_resource_identifier) | Defines the base portal URI | https://qa.clickberry.tv |
| JiraIssueCollectorUri | [URI](http://en.wikipedia.org/wiki/Uniform_resource_identifier) | Defines the JIRA Issue collector URI | https://clickberry.atlassian.net/rest/collectors/1.0/template/custom/35752596 |

