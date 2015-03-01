Name | Type | Req. | Res. | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
Message | String | + | N/A | Sets a status message. | 
ScreenshotUrl | URI | * | N/A | Sets a status image. | <ul><li>Valid URI</li></ul> 
Token | String | * | N/A | Sets a token (used if user was not authorized via Twitter). | <ul><li>0 < Length <= 64</li></ul> 
TokenSecret | String | * | N/A | Sets a token secret (used if user was not authorized via Twitter). | <ul><li>0 < Length <= 64</li></ul> 
