##I want to use database <<`insert db here`>> instead of taffydb

The eurostatDb.js module holds data while the web page is open. For this, it uses taffydb.js. 

####Q: Can I use another database?

####A: Yes, you can...

You _can_ use your own database to store data. 

In order to use and query a different database, you can use the `.fetchData()` method. The `callback` function in this method has a `rst` argument (see the [[reference|Reference]]), which can be saved to any database you want, like so:

```js
db = eurostatDb();
db.initTable("demo_pjan", {FREQ: "A", AGE: "TOTAL"}, {startYear: 1995, endYear: 2015}, function () {
    db.fetchData("demo_pjan", {SEX: ["T", "M", "F"], GEO:["BE", "NL", "LU"]}, function (error, rst) {
        //1: save rst to db of your choosing
        //2: query db according to its rules and use the data
    });
});
```

Note that, although taffydb is no longer being queried by your code, it is still being used behind the scenes to hold data and to check which data has already been fetched before. Accordingly, it still needs to be included in you project.

Also note that, the `rst` (recordset) only contains the records that are _new_, so you can store the data into your own database without checking for duplicates.

You can now also store the data in your own database more 'permanently' than eurostatDb.js can, which always needs to 'refetch' data whenever the page is left and revisited.

####...but

But eurostatDb _cannot_ use this database to retrieve data from.

The `.fetchRst()` and `.getRst()` will continue to use and query the taffydb inside the module instead of "your" database, so you will not want to use those. 

Especially `.fetchRst()` does not play nice with using a second database, as it will go and fetch any missing data when it's being called. This means it fills the taffydb without returning the records it added, meaning the second database is going to be out of sync (i.e., be missing data).

As written in the [[issues and development|Known issues and future development]] section, in some future time another database might be considered for use. If you have any thoughts on this, be sure to let me know!