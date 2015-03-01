Name | Type | Request | Response | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
CompanyName | String | * | N/A | Sets a company name. | <ul><li>Length must not be greater than 100 characters.</li></ul> 
EIN | String | * | N/A | Sets a Employer Identification Number. | <ul><li>Applicable for US only</li><li>Number format: 00-0000000</li></ul> 
Country | String | + | N/A | Sets a company country name. | <ul><li>Valid [ISO 3166-1 alpha-2](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code</li></ul> 
Address | String | * | N/A | Sets a company address. | <ul><li>Length must not be greater than 320 characters</li></ul> 
ZipCode | String | + | N/A | Sets a postal zip code. | <ul><li>Required</li><li>Value should have one of the following formats (X - digit): <ul><li>XXXXX-XXXX</li><li>XXXXX</li><li>XXXXXX</li></ul></li></ul> 
PhoneNumber | Number | * | N/A | Sets a company phone number. | <ul><li>Length must not be greater than [15 characters](http://en.wikipedia.org/wiki/Telephone_numbering_plan)</li></ul> 
Email | String | + | N/A | Sets an e-mail address. | <ul><li>Required</li><li>E-mail format</li><li>E-mail is unique</li><li>Length must not be greater than 320 characters</li></ul> 
ContactPerson | String | * | N/A | Sets a contact person name. | <ul><li>Length must not be greater than 100 characters</li></ul> 
