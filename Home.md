eurostatDb.js is a JavaScript library for fetching and storing (in memory) data from [eurostat's API](http://epp.eurostat.ec.europa.eu/portal/page/portal/sdmx_web_services/getting_started/rest_sdmx_2.1).

## Why

Eurostat provides a wealth of information -- it's just pretty hard to get to and use. It provides the data over its API in a very 'rich' xml format that is a bit too overwhelming for many uses. This library aims at making things easier for use in javascript web applications.

## Versions

The library has been changed to use promises instead of callbacks from v1+. v0+ has been deprecated and should no longer be used.

## Sample use

v1+:
```js
db = eurostatDb();
db.tblQinit("demo_pjan", {FREQ: "A", AGE: "TOTAL"}, {startYear: 1995, endYear: 2015}); //1
db.rstQ("demo_pjan", {SEX: "T", GEO: "NL"}, "TIME ASEC") //2
    .then(function (rst) {
        $("div#info").prepend("<h2>Total population in the Netherlands:</h2>");
        rst.forEach(function (r) {$("ul").append("<li>In " + r.TIME + ": " + r.OBS_VALUE + "</li>");});//3
    })
    .catch(function (e) {alert(e);});
```
v0+ (deprecated):
```js
db = eurostatDb();
db.initTable("demo_pjan", {FREQ: "A", AGE: "TOTAL"}, {startYear: 1995, endYear: 2015}, function () {//1
    db.fetchRst("demo_pjan", {SEX: "T", GEO:"NL"}, "TIME ASEC", function (error, rst) {//2

        if (error) {alert (error); return;}
        $("div#info").prepend("<h2>Total population in the Netherlands:</h2>");
        rst.forEach(function(r) {$("ul").append("<li>In " + r.TIME + ": " + r.OBS_VALUE + "</li>");});//3
    });
});
```
The result is shown [[here|Example (v1)]] (v0 [[here|Example (v0)]]).

A more elaborate sample can be found [[here|Elaborate example (v1)]] (v0 [[here|Elaborate example (v0)]]).

## Reference

A description of all methods can be found in the library [[reference|Library reference]].


## Dependencies

eurostatDb.js depends on 
* jQuery (http://jquery.com/)
* q (https://github.com/kriskowal/q) to provide promises
* xml2json (https://github.com/abdmob/x2js) to convert xml into json
* taffydb (https://github.com/typicaljoe/taffydb) to store information

so be sure to include those. 

Also, the file `all_latest_ESTAT_references=none_detail=full.xml` which contains the dataflow names and descriptions, must be located in the `js/` directory.

#### I want to use database <<`insert database here`>> instead of taffydb

Check [[this page|Other database]] out.


## Known issues and future development

Problems and ideas are found [[here|Known issues and future development]].