# eurostatDb.js

eurostatDb.js is a JavaScript library for fetching and storing (in memory) data from eurostat's API.


### Why

Eurostat provides a wealth of information -- it's just pretty hard to get to and use. It provides the data over its API in a very 'rich' xml format that is a bit too overwhelming for many uses. This library aims at making things easier for use in javascript web applications.


### Dependencies

eurostatDb.js depends on 
* jQuery (http://jquery.com/)
* xml2json (https://github.com/abdmob/x2js) to convert xml into json
* taffydb (https://github.com/typicaljoe/taffydb) to store information
so be sure to include those. 

Also, the file ```all_latest_ESTAT_references=none_detail=full.xml``` which contains the dataflow names and descriptions, must be located in the ```/js``` directory.


### Known issues and future development
