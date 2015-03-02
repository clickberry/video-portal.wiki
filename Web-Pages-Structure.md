# Overview
This document contains list of portal pages and available actions.

# Sitemap
Page | Auth | Role | Content | Actions | Address 
:-- | :-- | :-- | :-- | :-- | :-- 
Front Page | No |  | <ul><li>Authentication block</li></ul> | <ul><li>Authentication</li><li>Restore password</li></ul> | / 
Welcome Page | Yes |  | <ul><li>List of videos</li><li>Filter block</li><li>Storage space</li></ul> | <ul><li>Filter videos by name</li><li>Order by name / date</li></ul> | /
Restore Password | No |  | <ul><li>Email</li></ul> | <ul><li>Send e-mail with a confirmation link</li></ul> | /account/recovery
Recovery Mail Sent | No |  | <ul><li>Email text</li></ul> |  | /account/emailsend 
Change password | No |  | <ul><li>New password</li><li>Confirmation</li></ul> | <ul><li>Change password</li></ul> | /account/setpassword/?e={id1}&i={id2}
Set New Password | No |  | <ul><li>New password</li><li>Confirmation</li></ul> | <ul><li>Set new password</li></ul> | /account/setpassword/?code={code} 
Password Changed | No |  | <ul><li>Success message</li></ul> | <ul><li>Redirect on index</li></ul> | /
Invalid Code | No |  | <ul><li>Invalid code text</li></ul> |  | 
Authentication via ACS | No |  | <ul><li>Redirect to the Welcome page</li></ul> |  | /account/iplogin 
User Profile | Yes |  | <ul><li>Personal information</li><li>List of e-mails</li><li>Change password block</li><li>Storage utilization</li></ul> | <ul><li>Change personal information</li><li>Manage e-mails</li><li>Change password</li></ul> | /profile

