Name | Type | Req. | Res. | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
E | String | + | N/A | Sets an encrypted link expiration date. | 
I | String | + | N/A | Sets an encrypted link id. | 
Password | String | + | N/A | Sets a password. | <ul><li>6 <= Length <= 100</li><li>Non empty string ("") or not contains only white-space characters</li></ul> 
Confirmation | String | + | N/A | Sets a password confirmation. | <ul><li>Equals to Password value.</li></ul> 