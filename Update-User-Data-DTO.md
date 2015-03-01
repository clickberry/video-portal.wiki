Name | Type | Req. | Res. | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
UserName | String | + | N/A | Sets a user name. | <ul><li>Non empty string ("") or not contains only white-space characters</li><li>Length must not be greater than 64 characters.</li></ul> 
City | String | * | N/A | Sets a user city. | <ul><li>Length must not be greater than 64 characters.</li></ul> 
Country | String | * | N/A | Sets a user country. | <ul><li>Length must not be greater than 64 characters.</li></ul> 
Timezone | String | * | N/A | Sets a user timezone. | <ul><li>Length must not be greater than 64 characters.</li></ul> 
Email | String | * | N/A | Sets an user email. | <ul><li>Valid email.</li></ul> 
NotifyOnVideoComments | Boolean | * | N/A | Sets user video comments notification. | 
