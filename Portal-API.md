# Overview
The following document describes the ASP.NET Portal REST API.

# API
REST API is a conceptual part of Portal. General case of Portal REST API is a business layer back-end model served as a repository for user projects, videos, images and other multimedia data types.

API name | Address | Description | Version | Apps
:-- | :-- | :-- | :-- | :-- 
Session | /api/accounts/session | Provides account e-mail/password authentication. | 2.0.0 | <ul><li>CIC</li></ul> 
IP Session | /api/accounts/ipsession | Provides account Windows Azure ACS authentication. | 2.0.0 | <ul><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul>