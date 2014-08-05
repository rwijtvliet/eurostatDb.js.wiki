[Objects](#objects)
* [Objects](#objects) - convert between data and visual encodings
* [dsd object] (<#dsd object>)
* [dsd object] (#<dsd object>)
* [dsd object] (#dsdobject)
* [dsd object] (#dsd_object)
* [dsd object] (<##dsd object>)
* [dsd object] (##<dsd object>)
* [dsd object] (##dsdobject)



## [test](test)
test 1
 
## [d3.scale (Scales)](Scales) 
blabla


eurostatDb.js provides a module function `eurostatDb()`, with methods used to fetch and return data. Many methods are asynchronous and rely on a callback function, though some are synchronous and return locally stored (i.e., previously fetched) data directly.

Having called and saved `eurostatDb()` into a variable,
```js
var db = eurostatDb();
```
we can start calling its methods.

# Dataflow

##### `.fetchDfs([filter [, callback]])`
Prepare dataflow objects that describe what data are available from eurostat server. (asynchronous)

Arguments: 
* (optional) filter word, or array with filter words, of which dataflow name or dataflow description must include >=1 to be saved. If omitted or "": all available on eurostat server.
* (optional) callback function with as argument the error object (if applicable) and a clone of the array of df objects.

Return: eurostatDb module itself.

 



# Objects
What follows is a description of the objects that are used by eurostatDb.js.

## dataflow (df) object
Gives description of dataflow.

```js
{
   name: "dataflowname",
   descrs: ["descrEn", "descrDe", "descrFr"]
}
```
* Descriptions are provided by Eurostat in English, German, and French.


# dsd object

Describes how the data of a dataflow is structured.

```js 
{
    name: "dataflowname",
    dimensions: ["field", ...],
    concepts: ["field", ...],
    codelists: [{name: "codelistname", codes: [{name:"codename", descr:""}, ...]}, 
                 ...
               ]
}
```
* The `dimensions` are the fields for which values must be given in order to uniquely specify a data point in this dataflow.
* The `concepts` are the fields that are returned by the Eurostat API. These are the `dimensions`, the value, and possibly some flags or remarks describing the quality of the data.
* The `codelists` show which values are possible for each of the `dimensions` and for most of the `concepts`.  


**table (tbl) object**

Holds the fetched data and its description.

```js 
{
    name: "dataflowname",
    dsd: <<dsd object, see above>>,
    varDims: ["field", ...],
    fixDims: ["field", ...],
    fixDimFilter: {field1:"value1", field2:"value2", ...},
    fields: ["field", ...], 
    data: TAFFY database
}
```
* The `fixDims` is the subset of `dimensions` (in the dsd object), for which the values were fixed when initialising the table. The values they were given is stored in the `fixDimFilter`.
* The `varDims` is the subset of `dimensions` (in the [dsd object] (##dsd_object)), for which the values were _not_ fixed when initialising the table. The values must be specified whenever fetching data.
* The `fields` is the subset of `concepts` (in the dsd object), for which the values were _not_ fixed when initialising the table. It are the fields that are actually stored in the database (as compared to `concepts`, which are all fields that might be returned by the Eurostat API).