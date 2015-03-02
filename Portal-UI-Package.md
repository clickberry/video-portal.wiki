# Overview
For independent development of Portal UI added ability to change UI on fly by leveraging Azure Role configuration settings.

To utilize this feature zip package with UI resources should be published on http server and [Portal Setting](Portal Settings) *PortalUIPackageUri* of cloud service should be changed in Azure Management Portal.

UI package includes Portal static files. Typical package contents:
```
/Cdn/*
/Content/*
/Scripts/*
/Views/*
crossdomain.xml
favicon.png
robots.txt
```