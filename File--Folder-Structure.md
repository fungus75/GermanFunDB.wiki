Starting from a given basefolder the folowing files and subfolders are found:

# Folder-Layout
basefolder:
* source-index-file webidx
* subfolders web_INDEX for each source, INDEX stands for the index-id, started by 0

Content of web_<index> subfolder:
* web-info file info
* subfolder jokes for all jokes

Content of the jokes subfolder:
* joke-index file jokeidx
* for each joke a file named joke_INDEX, INDEX stands for the index-id, started by 0


# Index-Files
## Content of the webidx-file:
Only the number of the last used web_<index>-subfolder. If the file does not exist, the database has no sources attached (or is no FunDB Database)

## Content of the jokeidx-file:
Only the number of the last used joke_<index>-file within the current subfolder. IF the file does not exist, the current subfolder (typically web_<index>/jokes) has no stored jokes.

# Data-Files
## Content of the Web-Info File info:
JSON-Encoded file in such a format:

{"param": {"url": "https://www.sms.at/smartzone/sms-sprueche/blondinenwitze-59/", "type": "joke", "crawler": "smsat", "workdir": "C:/temp/GermanFunDB/Temp"}, "timestamp": "2022-01-31 21:35:46.226460"}

* all parameters in the param-structure are the parameters passed to the extractor for that source.
* the parameter timestamp stores the timestamp when the extraction for that source have been started

## Content of the Joke-file joke_<index>:
JSON-Encoded file in such a format:

{"joketext": "Eine Blondiene hat einen Schminkspiegel in der Hand und sagt: \"die da drinnen, die kenne ich!\" Schaut die andere rein und sagt: \"Ja, dass bin ja ich!\"", "author": null, "postedtime": null, "likes": null}

* joketext: the joke text itself
* author: the name of the author, or null
* postedtime: the time when this joke was posted, or null
* likes: the number of likes, or null




