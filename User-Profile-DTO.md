Name | Type | Request | Response | Description 
:-- | :-- | :-- | :-- | :-- 
Id | String | N/A | + | Gets a profile identifier. 
UserName | String | N/A | + | Gets a user name. 
City | String | N/A | * | Gets a user city. 
Country | String | N/A | * | Gets a user country. 
Timezone | String | N/A | * | Gets a user timezone. 
Email | String | N/A | + | Gets a user email. 
MaximumDiskSpace | Int64 | N/A | + | Gets a user's maximum disk space in bytes. 
UsedDiskSpace | Int64 | N/A | + | Gets a user's used space in bytes. 
NotifyOnVideoComments | Bool | N/A | + | Gets a user video comments notification. 
AvatarUrl | String | N/A | * | Gets a user's avatar url. 
Memberships | Collection of [Identity Type](Identity Type Enum) | N/A | + | Gets a list of memberships. 
Followers | Collection of [Follower](Follower Dto) | N/A | + | Gets a list of followers.
