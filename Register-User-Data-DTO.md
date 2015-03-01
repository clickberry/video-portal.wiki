Name | Type | Req. | Res. | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
UserName | String | + | N/A | Sets an user name. | <ul><li>Non empty string ("") or not contains only white-space characters</li><li>Length must not be greater than 64 characters.</li></ul> 
Email | String | + | N/A | Sets an e-mail address. | <ul><li>E-mail format</li><li>Non empty string ("") or not contains only white-space characters</li><li>E-mail is unique</li><li>Length must not be greater than 320 characters.</li></ul> 
Password | String | + | N/A | Sets a password. | <ul><li>6 <= Length <= 100</li><li>Non empty string ("") or not contains only white-space characters.</li></ul> 
ConfirmPassword | String | + | N/A | Sets a password confirmation. | <ul><li>Equals to Password value</li></ul> 
