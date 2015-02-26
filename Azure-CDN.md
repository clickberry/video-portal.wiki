# Overview

Current page describes [Azure CDN services](http://azure.microsoft.com/en-us/services/cdn/) used in the application.

Azure CDN nodes are located in the different part of the world. On the first request they fetch data from source service and cache it which significantly and reduces web page load time.

# Portal

One CDN endpoint used for cloud Portal cloud service to deliver portal's assets like images, css, js files.

# Storage

One CDN endpoint used for Blob Storage account to deliver static files like player files and images.
