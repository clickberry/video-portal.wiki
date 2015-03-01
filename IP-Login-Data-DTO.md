Name | Type | Request | Response | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
Type | String | * | N/A | Token type. | <ul><li>ACS</li><li>Facebook</li><li>Twitter</li><li>Vk</li><li>Odnoklassniki</li></ul> 
Token | String | + | N/A | Security token. | <ul><li>Non empty string ("") or not contains only white-space characters</li><li>Valid token value</li></ul> 
TokenSecret | String | * | N/A | Security token secret | <ul><li>Non empty string ("") or not contains only white-space characters</li><li>Valid token secret value</li></ul> 
