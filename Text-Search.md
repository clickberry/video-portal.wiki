# Overview
Text search feature within Portal Front-end components to filter data collections (project name, user name, etc.)

# MongoDB Text Search
As soon as a table storage used MongoDB we're using [Text Indexes](http://docs.mongodb.org/manual/core/index-text/). It allows to index string content within collection for a specific language and default language is english.

Each language contains list of [stop words](http://docs.mongodb.org/manual/core/index-text/#supported-languages-and-stop-words), which excluded in stemming engine. Current list of stop words is hard coded in server binaries and are available in the [MongoDB server repository](https://github.com/mongodb/mongo/blob/v2.6/src/mongo/db/fts/stop_words_english.txt).

More complete description of how works text search can be found at the [following page](http://docs.mongodb.org/manual/core/index-text/#index-text-text-search).

**Note**: For each query to text index determined score, so *"Take a look at this!"* can be retrieved in query *"It's worth a look!"* since it contains "look" word.

