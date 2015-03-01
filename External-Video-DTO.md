Name | Type | Request | Response | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
ProductName | String | + | + | Gets a product name. | <ul><li>0 < Length <= 256</li></ul> 
VideoUri | URI | + | + | Gets a video URI. | <ul><li>Valid URI</li><li>0 < Length < [1011](http://docs.mongodb.org/manual/reference/limits/#Index-Key)</li></ul> 
AcsNamespace | String| N/A | + | Gets an ACS namespace. | 

## Notice
For consistent sorting and filtration we should use same URL format within client applications:
* https if preferred;
* domain name and query parameters name in the lower case;
* no hash tags.

```
https://mysite/video/1
```

For instance, for youtube videos URL should be in the following format:
```
https://www.youtube.com/watch?v=%id%
```