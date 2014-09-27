A short sample of how to use the eurostatDb.js library.

Fetching population data for Netherlands and print to screen.

## Code
```html
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title>eurostatDb.js</title>
</head>
<body>
    <div id="info"><ul></ul></div>

    <script type="text/javascript" src="js/vendor/jQuery/jquery-2.1.1"></script>
    <script type="text/javascript" src="js/vendor/x2js-v1.1.5/xml2json.js"></script>
    <script type="text/javascript" src="js/vendor/taffy/taffy.js"></script>
    <script type="text/javascript" src="js/eurostatDb.js"></script>
    <script>
        db = eurostatDb();
        db.initTable("demo_pjan", {FREQ: "A", AGE: "TOTAL"}, {startYear: 1995, endYear: 2015}, function () {//1
            db.fetchRst("demo_pjan", {SEX: "T", GEO:"NL"}, function (error, rst) {//2

                $("div#info").prepend("<h2>Total population in the Netherlands:</h2>");
                if (error) {alert (error); return;}
                rst.forEach(function(r) {$("ul").append("<li>In " + r.TIME + ": " + r.OBS_VALUE + "</li>");});//3
            });
        });
    </script>
</body>
</html>
```

## Explanation

What's happening here?

Line 1 specifies the name of the dataflow that I'm interested in, and fixes some of its dimensions and the time period. That way, annual data and age aggregates are always fetched, from the time period between 1995 and 2015.

Line 2 fetches data for total population of Netherlands. This is done as a callback to make sure the table is ready to receive the data.

Line 3 then uses this data to make a list.



## Result

In browser:

![sample output](https://dl.dropbox.com/s/ecenju4u1w2jr9j/sample.png)

## More information

For a detailed description of all methods, see the library's [[reference|Library reference]].