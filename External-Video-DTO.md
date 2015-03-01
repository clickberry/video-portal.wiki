Name | Type | Request | Response | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
ProductName | String | + | + | Gets a product name. | <ul><li>0 < Length <= 256</li></ul> 
VideoUri | URI | + | + | Gets a video URI. | <ul><li>Valid URI</li><li>0 < Length < [1011](http://docs.mongodb.org/manual/reference/limits/#Index-Key)</li></ul> 
AcsNamespace | String| N/A | + | Gets an ACS namespace. | 