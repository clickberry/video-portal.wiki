Name | Type | Request | Response | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
Id | String | N/A | + | Gets or sets a identifier. | 
Name | String | + | + | Gets or sets a name. | <ul><li>Non empty string ("") or not contains only white-space characters</li><li>Length must not be greater than 256 characters.</li></ul> 
Description | String | * | + | Gets or sets a description. | <ul><li>Length < 32768.</li></ul> 
Created | Date | N/A | + | Gets or sets a creation date. | 
PublicUrl | URI | N/A | + | Gets a public video page url. | 
ProjectType | Enum | * | + | Gets or sets a type. | <ul><li>Valid [project type](Project Type Enum) value</li></ul> 
ProjectSubtype | Enum | * | + | Gets or sets a subtype. | <ul><li>Valid [project subtype](Project Subtype Enum) value</li></ul> 
Access | Enum | * | + | Gets or sets an access | <ul><li>Valid [access](Project Access Enum) value</li></ul> 
EnableComments | Boolean | * | + | Gets or sets a value indicating whether is enable comments. | 
