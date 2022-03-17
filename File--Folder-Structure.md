Starting from a given basefolder the folowing files and subfolders are found:

basefolder:
* source-index-file webidx
* subfolders web_<index> for each source, index starts by 0

Content of web_<index> subfolder:
* web-info file info
* subfolder jokes for all jokes

Content of the jokes subfolder:
* joke-index file jokeidx
* for each joke a file named jokeidx



Content of the webidx-file:
Only the number of the last used web_<index>-subfolder. If the file does not exist, the database has no sources attached (or is no FunDB Database)
