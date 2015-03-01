Name | Type | Request | Response | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
Name | String | + | N/A | Gets or sets a name. | <ul><li>Non empty string ("") or not contains only white-space characters</li><li>Length must not be greater than 256 characters.</li></ul> 
Description | String | * | N/A | Gets or sets a description. | <ul><li>Length <= 32768.</li><li>Non empty string ("") or not contains only white-space characters</li></ul> 
EnableComments | Boolean | * | N/A | Gets or sets a value indicating whether is enable comments. | <ul><li>True / False.</li></ul> 
ProjectType | Enum | + | N/A | Gets or sets a type. | <ul><li>Valid [type](Project Type Enum) value</li></ul> 
ProjectSubtype | Enum | + | N/A | Gets or sets a subtype. | <ul><li>Valid [subtype](Project Subtype Enum) value</li></ul> 
Access | Enum | + | N/A | Gets or sets an access | <ul><li>Valid [access](Project Access Enum) value</li></ul> 
VideoUri | URI | + | N/A | Gets a video URI. | <ul><li>Valid URI</li><li>0 < Length <= 1011</li></ul> 
ProductName | String | + | N/A | Gets a product name. | <ul><li>Length <= 256</li><li>Required</li></ul> 
Avsx | File | * | N/A | Get or sets an avsx file. | <ul><li>File content contains "\<avsx" value within first 1024 bytes.</li></ul> 
Screenshot | File | * | N/A | Get or sets a screenshot file. | <ul><li>Media file which contains Image Format value in range ("JPEG", "GIF", "Bitmap", "PNG")</li></ul> 
