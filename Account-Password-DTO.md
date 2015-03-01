Name | Type | Request | Response | Description | Validations 
:-- | :-- | :-- | :-- | :-- | :-- 
OldPassword | String | + | N/A | Gets or sets an old account password. | <ul><li>6 <= Length <= 100</li></ul> 
NewPassword | String | + | N/A | Gets or sets a new account password. | <ul><li>6 <= Length <= 100</li></ul> 
ConfirmPassword | String | + | N/A | Gets or sets a password confirmation. | <ul><li>NewPassword equals to ConfirmPassword</li></ul> 