##or: I want to use database <<insert db here>> instead of taffydb

The eurostatDb.js module holds data while the web page is open. For this, it uses taffydb.js. 

##Q1: Can I use another database?

##A1: Yes, you can. Kinda.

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

Note that, although taffydb is no longer queried, it is still being used behind the scenes to hold data and to check which data has already been fetched before. Accordingly, it still needs to be included in you project.

Also note that, the `rst` only contains _missing_ data, so you can store the data into your own database without checking for duplicates.




Note that this `rst` (recordset) only contains the records that are _new_, so that 

There are many great databases out there to hold on the client side. "Hold", meaning that the data is only accessible during the time the user is on the web page. As soon as the data 

 in order not to confuse it with _store_, which is taken to mean storage 