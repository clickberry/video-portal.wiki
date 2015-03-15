# Overview
Portal implemented in C# language with a target for .NET Framework 4.5. It also uses JavaScript for a front-end development.

* [Code Style Conventions](#code-style-conventions)
* [Development Infrastructure](#development-infrastructure)

# Code Style Conventions
Portal developers should follow the code style conventions:

* Asynchronous methods should be named with [Async](https://msdn.microsoft.com/en-us/library/hh873175(v=vs.110).aspx) suffix.
* DAL entities should be named with Entity suffix. (XXXEntity)
* BLL entities should be named with Domain prefix. (DomainXXX)
* DTO entities should be named without suffix and prefix. (XXX)
* Empty string constants should be defined as `string.Empty`.

# Development Infrastructure

## Software
*IDE*: Visual Studio 2013

*Frameworks & SDKs*:
* Visual Studio 2013 Update 3
* [Azure .NET SDK 2.5](http://go.microsoft.com/fwlink/p/?linkid=323510&clcid=0x409)

## Local Portal URLs
When running in Azure Emulator Portal roles should have next URLs:
* Front-end: HTTPS - 127.0.0.1:444, HTTP: 127.0.0.1:81
* Middle-end: HTTP - 127.0.0.1:8080

Currently in the local development environment we unable to use valid SSL certificate. To solve this issue we should add following line to the C:\Windows\System32\Drivers\etc\hosts:

    127.0.0.1 local.clickberry.tv

*Note*: After that we should request local pages by local.clickberry.tv.