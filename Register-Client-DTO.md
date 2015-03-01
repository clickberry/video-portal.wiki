Name | Type | Req. | Res. | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
Email | String | + | N/A | Sets an e-mail address. | <ul><li>Required</li><li>E-mail format</li><li>E-mail is unique</li><li>Length must not be greater than 320 characters</li></ul> 
ConfirmEmail | String | + | N/A | Sets an e-mail address confirmation | <ul><li>Email equals to ConfirmEmail</li></ul> 
Password | String | + | N/A | Sets a password | <ul><li>Required</li><li>Required</li>6 <= Length <= 100</ul> 
ConfirmPassword | String | + | N/A | Sets a password confirmation | <ul><li>Password equals to ConfirmPassword</li></ul> 
Country | String | + | N/A | Sets a company country name | <ul><li>Valid [ISO 3166-1 alpha-2](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code</li></ul> 
CompanyName | String | * | N/A | Sets a company name | <ul><li>Length must not be greater than 100 characters</li></ul> 
EIN | String | * | N/A | Sets a Employer Identification Number | <ul><li>Applicable for US only</li><li>Number format: 00-0000000</li></ul> 
Address | String | * | N/A | Sets a company address | <ul><li>Length must not be greater than 320 characters</li></ul> 
ZipCode | String | + | N/A | Sets a postal zip code | <ul><li>Required</li><li>Value should have one of the following formats (X - digit): <ul><li>XXXXX-XXXX</li><li>XXXXX</li><li>XXXXXX</li></ul></li></ul> 
PhoneNumber | Number | * | N/A | Sets a company phone number | <ul><li>Length must not be greater than 64 characters</li></ul> 
ContactPerson | String | * | N/A | Sets a contact person name | <ul><li>Length must not be greater than 100 characters</li></ul> 
