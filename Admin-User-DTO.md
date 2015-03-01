Name | Type | Request | Response | Description 
:-- | :-- | :-- | :-- | :-- 
AppName | String | N/A | + | Gets an application name. 
UserId | String | + | + | Gets or sets user identifier. 
UserName | String | N/A | * | Gets a user name. 
Email | String | N/A | N/A | Special field for OData filtration.
Created | Date | N/A | + | Gets a creation date. 
UsedStorageSpace | Long | N/A | + | Gets used online storage space in bytes. 
MaximumStorageSpace | Long | N/A | + | Gets maximum online storage space in bytes. 
VideosCount | Int32 | N/A | + | Gets a number of user projects. 
Memberships | List of Membership objects | N/A | + | Gets a list of [user memberships](Admin User Membership DTO).
Password | String | * | N/A | Sets a new user password. 
ProductType | Int32 | N/A | + | Gets a product type.
ProductName | String | N/A | * | Gets a product string representation. 
