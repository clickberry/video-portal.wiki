Name | Type | Request | Response | Description 
:-- | :-- | :-- | :-- | :-- 
Id | String | N/A | + | Gets an id.
Name | String | N/A | + | Gets a name.
Description | String | N/A | + | Gets a description.
Avsx | String | N/A | + | Gets an avsx file URI.
Created | DateTime | N/A | + | Gets a creation date.
IsEditable | Boolean | N/A | + | Gets a value indication whether is editable by current user.
PublicUrl | URI | N/A | + | Gets a public video page url.
Videos | Collection of [Watch Video](Watch Video DTO) | N/A | + | Gets a collection of videos. 
Screenshots | Collection of [Watch Screeenshot](Watch Screenshot DTO) | N/A | + | Gets a collection of screenshots.
HitsCount | Int64 | N/A | + | Gets a hits count.
External | [External Video](External Video DTO) | N/A | + | Gets an external video. 
ScreenshotUrl | URI | N/A | + | Gets a custom screenshot URI.
State | Integer | N/A | + | Gets a current video state: 0 - "Uploading", 1 - "Encoding", 2 - "Ready".
Generator | Integer | N/A | + | Gets a value indicating [generator identifier](Products Format).
ProjectType | Integer | N/A | + | Gets a [type](Project Type Enum).
ProjectSubtype | Integer | N/A | + | Gets a [subtype](Project Subtype Enum).
Access | Integer | N/A | + | Gets a [access](Project Access Enum).
CommentsCount | Integer | N/A | + | Gets a comments count. 
UserId | String | N/A | + | Gets a user identifier. 
EnableComments | Boolean | N/A | + | Gets a value indicating whether comments are enabled.

