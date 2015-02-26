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