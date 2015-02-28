# Overview
Current page describes Portal e-mail notifications.

# Email Template Matrix
Following table demonstrate correlation between [products](Products Format) and e-mail templates.

Product | User Registration | First Project | Password Recovery | Client Activation | Client Payment
:--- | :--- | :--- | :--- | :--- | :---
CIC PC | `REGISTRATION` | `FIRST PROJECT` | `PASSWORD RECOVERY` |  | 
CIC MAC | `REGISTRATION` | `FIRST PROJECT` | `PASSWORD RECOVERY` |  | 
CIC IPAD | `REGISTRATION` | `FIRST PROJECT` | `PASSWORD RECOVERY` |  | 
Tagger IPHONE | `REGISTRATION` | `FIRST TAG` | `PASSWORD RECOVERY` |  | 
Tagger Android | `REGISTRATION` | `FIRST TAG` | `PASSWORD RECOVERY` |  | 
ImageShack YouTube Extension |  | `IMAGESHACK REGISTRATION` | `PASSWORD RECOVERY` |  | 
Standalone YouTube Extension |  | `REGISTRATION` | `PASSWORD RECOVERY` |  | 
YouTube Player Extension | `REGISTRATION` |  | `PASSWORD RECOVERY` |  | 
Daily Motion Extension | `REGISTRATION` |  | `PASSWORD RECOVERY` |  | 
Other / Web | `REGISTRATION` |  |  | `CLIENT ACTIVATION` | `PAYMENT COMPLETED` `PAYMENT FAILED` `PAYMENT REFUNDED`

# Templates
Name | Link
:-- | :---
`REGISTRATION` | [UserRegistration.html](../blob/master/Source/FrontEnd/Portal.Resources/Emails/UserRegistration.html)
`IMAGESHACK REGISTRATION` | [UserRegistrationImageshack.html](../blob/master/Source/FrontEnd/Portal.Resources/Emails/UserRegistrationImageshack.html)
`FIRST TAG` | [ProjectFirstTagger.html](../blob/master/Source/FrontEnd/Portal.Resources/Emails/ProjectFirstTagger.html)
`FIRST PROJECT` | [ProjectFirstCic.html](../blob/master/Source/FrontEnd/Portal.Resources/Emails/ProjectFirstCic.html)
`PASSWORD RECOVERY` | [UserRecovery.html](../blob/master/Source/FrontEnd/Portal.Resources/Emails/UserRecovery.html)
`CLIENT ACTIVATION` | [ClientActivation.html](../blob/master/Source/FrontEnd/Portal.Resources/Emails/ClientActivation.html)
`PAYMENT COMPLETED` | [PaymentCompleted.html](../blob/master/Source/FrontEnd/Portal.Resources/Emails/PaymentCompleted.html)
`PAYMENT FAILED` | [PaymentFailed.html](../blob/master/Source/FrontEnd/Portal.Resources/Emails/PaymentFailed.html)
`PAYMENT REFUNDED` | [PaymentRefunded.html](../blob/master/Source/FrontEnd/Portal.Resources/Emails/PaymentRefunded.html)

# Limitations
* We can send e-mails to user with ip account only if he once provided us with his e-mail address via token or attached e-mail address to his account.

# Password Recovery
Please note, password recovery link lifetime is **15 minutes**.