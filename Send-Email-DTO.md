Name | Type | Req. | Res. | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
Emails | Collection of String | + | N/A | Gets or sets a list of email addresses of recipients. | <ul><li>E-mail format</li><li>Non empty string ("") or string with only white-space characters</li><li>Length of every string must not be greater than 320 characters.</li><li>List must contain not more than 100 elements (SendGrid limitation)</li></ul> 
Subject | String | + | N/A | Gets or sets a subject of message. | <ul><li>Non empty string ("") or string with only white-space characters</li><li>Length must not be greater than 320 characters.</li></ul> 
Body | String | + | N/A | Message body. | <ul><li>Non empty string ("") or string with only white-space characters</li><li>Length must not be greater than 32768 characters.</li></ul> 
