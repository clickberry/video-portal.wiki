To make this work clients have to add accept-language header to theirs requests.

For example:

Header Name | Example of Header Value
:-- | :-- 
Accept-Language: | ru-RU,ru;q=0.8,en-US;q=0.6,en;q=0.4

**Notice**: We take only first language ignoring others (that is done for performance reasons). User can always change language on front end's web interface.

Whenever user comes to front end the localization cookie is set.

Cookie Name | Example of Value
:-- | :-- 
lang | en-US