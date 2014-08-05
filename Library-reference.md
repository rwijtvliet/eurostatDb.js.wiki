Table of contents:

* [Introduction] (#intro)
* Methods concerning [dataflows] (#df)
    - [`.fetchDfs()`](#.fetchdfs): prepares dataflow objects that describe what data are available from eurostat server.
    - [`.dfNames()`](#.dfnames): dataflow names for which description has been fetched.
    - [`.df()`](#.df): gets [df object](#obj.df).
* Methods concerning [data structure definitions] (#dsd)
    - [`.fetchDsd()`](#.fetchdsd): fetches data structure definition for certain dataflow.
    - [`.dsdNames()`](#.dsdnames): dataflow names for which dsd has been fetched.
    - [`.dsd()`](#.dsd): gets [dsd object] (#obj.dsd)
    - [`.dimensions()`](#.dimensions): dimensions for a certain dataflow.
    - [`.codelistDict()`](#.codelistdict): dictionary object with codes, and their description, that can be used/found for certain field.
* Methods concerning [tables] (#tbl)
    - [`.initTable()`](#.inittable): (re)initialises table in database to hold data.
    - [`.tbl()`](#.tbl): gets [tbl object](#obj.tbl).
    - [`.tblNames()`](#.tblnames): dataflow names for which tbl has been initialised.
    - [`.varDims()`](#.vardims): variable dimensions for a certain table. 
    - [`.fixDims()`](#.fixdims): fixed dimensions for a certain table. 
    - [`.fixDimFilter()`](#.fixdimfilter): fixed dimensions, and their values, for a certain table. 
* Methods concerning [fetching data] (#fetch)
    - [`.fetchData()`](#.fetchdata): fetches certain data.
    - [`.getRst()`](#.getrst): gets data (record set) from local database.
    - [`.fetchRst()`](#.fetchrst): gets data (record set) from local database after fetching any data that might be missing.
* [Objects](#obj)
    - [df object](#obj.df)
    - [dsd object](#obj.dsd)
    - [tbl object](#obj.tbl)

#<a name="intro"></a> Introduction

eurostatDb.js provides a module function `eurostatDb()`, with methods used to fetch and return data. Many methods are asynchronous and rely on a callback function, though some are synchronous and return locally stored (i.e., previously fetched) data directly.

#### Before all else
Having called and saved `eurostatDb()` into a variable,
```js
var db = eurostatDb();
```
we can start calling its methods.

#### Abbreviations and definitions
In this document, the following abbreviations are used:
* df = dataflow: Eurostat data source, accessible through its API.
* dsd = data structure definition: scheme describing how the data from this source is structured.
* tbl = table: internal object in eurostatDb.js module used to hold the fetched data.


#<a name="df"></a> Dataflow

##<a name=".fetchdfs"></a> `.fetchDfs([filter [, callback]])`
Prepares dataflow objects that describe what data are available from eurostat server.

Arguments: 
* (optional) filter word, or array with filter words, of which dataflow name or dataflow description must include >=1 to be saved. If omitted or "": all available on eurostat server.
* (optional) callback function with as argument the error object (if applicable) and a clone of the array of [df objects](#obj.df).

Return: eurostatDb module itself.

##<a name=".dfnames"></a> `.dfNames()`

Arguments: none.

Return: Array of dataflow names for which description has been fetched.

##<a name=".df"></a> `.df(name)`

Arguments: dataflow name.

Return: clone of fetched [df object](#obj.df).


#<a name="dsd"></a> Data structure definition

##<a name=".fetchdsd"></a> `.fetchDsd(name [, callback]])`
Fetches, through eurostat server API, data structure definition, for certain dataflow.

Arguments: 
* dataflow name.
* (optional) callback function called after dsd retrieval, with as argument the error object (if applicable) and a clone of the fetched [dsd object](#obj.dsd).

Return: eurostatDb module itself.

##<a name=".dsd"></a> `.dsd(name)`

Arguments: dataflow name.

Return: clone of fetched [dsd object](#obj.dsd).

##<a name=".dsdnames"></a> `.dsdNames()`

Arguments: none.

Return: Array of dataflow names for which dsd has been fetched.

##<a name=".dimensions"></a> `.dimensions(name)`

Arguments: dataflow name.

Return: clone of array of dimensions for a certain dataflow.

##<a name=".codelistdict"></a> `.codelistDict([name [, field]])`
              
Dictionary object with codes, and their description, that can be used/found for certain field.

Arguments: 
* (optional) dataflow name. If omitted: for all dataflows.
* (optional) name of field (or dimension) of which the list of possible codes is wanted. If omitted: for all fieldnames.

Return: 
* if both specified:       object with {code: description}, for each code in the codelist
* if fieldname omitted:    object with {fieldname: {code: description}}, for each fieldname in the codelists-array.
* if dataflowname omitted: object with {dataflowname: {fieldname: {code: description}}}, for each dsd that has been fetched.


#<a name="tbl"></a> Table

##<a name=".inittable"></a> `.initTable(name [, fixDimFilter][, timePeriod][, callback]])`
(Re)initialises table in database to hold data. Runs [`.fetchDsd()`](#.fetchdsd) if [dsd object](#obj.dsd) not yet fetched.

Arguments: 
* dataflow name.
* (optional) fixDimFilter object, describing which dimensions are fixed to which values. Basic scheme: `{dimension: value}`.
* (optional) timePeriod object, describing time period of which to retrieve data. Basic scheme: `{startYear: xxxx, endYear: xxxx}`. Must contain at least one of the properties `startYear` and `endYear`. If omitted: all available years.
* (optional) callback function called after table initialisation, with as argument the error object (if applicable) and a clone of the [tbl object](#obj.tbl).

Return: eurostatDb module itself.

##<a name=".tbl"></a> `.tbl(name)`

Arguments: dataflow name.

Return: clone of [tbl object](#obj.tbl).

##<a name=".tblnames"></a> `.tblNames()`

Arguments: none.

Return: Array of dataflow names for which tbl has been initialised.

##<a name=".vardims"></a> `.varDims(name)`

Arguments: dataflow name.

Return: clone of array of variable dimensions for a certain table. These are used in fetching data from a dataflow to store in the table (see [`.fetchData()`](#.fetchdata)).

##<a name=".fixdims"></a> `.fixDims(name)`

Arguments: dataflow name.

Return: clone of array of fixed dimensions for a certain table. These are the dimensions for which a value was passed when initialising the table (see [`.initTable()`](#.inittable)).

##<a name=".fixdimfilter"></a> `.fixDimFilter(name)`

Arguments: dataflow name.

Return: clone of fixDimFilter object, describing which dimensions are fixed to which values. Basic scheme: {dimension: value}. This is the object that was passed when initialising the table (see [`.initTable()`](#.inittable)).



#<a name="fetch"></a> Fetching data

##<a name=".fetchdata"></a> `.fetchData(name, varDimFilter [, callback])`
Fetches certain data, through eurostat server API.

Arguments: 
* dataflow name.
* varDimFilter object, describing which dimensions are fixed to which values. Basic scheme: `{dimension: value}`. Here, the `value` can also be an array to fetch for multiple values of a dimension, or "" (empty string) to fetch all available values of a dimension.
* (optional) callback function called when ALL data is available, with as argument the error object (if applicable) and the records that were fetched to complete the data.

Return: eurostatDb module itself.

##<a name=".getrst"></a> `.getRst(name, fieldFilter [, orderString])`
Gets data (record set) from local database.

Arguments: 
* dataflow name.
* fieldFilter object.
* (optional) order string, e.g. "OBS_VALUE asec" or "TIME desc". If omitted: ordered by ascending TIME field value.

Return: array with records; each record is object with scheme `{field: value}`.

NB: `.getRst()` is a synchronous function. If data is available from API, but not fetched yet, `.getRst()` does not wait to retrieve those data.


##<a name=".fetchrst"></a> `.fetchRst(name, fieldFilter [, orderString][, callback])`
gets data (record set) from local database after fetching, through eurostat API, any data that might be missing.

Arguments: 
* dataflow name.
* fieldFilter object.
* (optional) order string, e.g. "OBS_VALUE asec" or "TIME desc". If omitted: ordered by ascending TIME field value.
* (optional) callback function called after all data is available, with as argument the error object (if applicable) and the record set. The record set is an array with records; each record is object with scheme `{field: value}`.

Return: eurostatDb module itself.



#<a name="obj"></a> Objects
What follows is a description of the objects that are used by eurostatDb.js.

##<a name="obj.df"></a> dataflow (df) object
Gives description of dataflow.

```js
{
   name: "dataflowname",
   descrs: ["descrEn", "descrDe", "descrFr"]
}
```
* Descriptions are provided by Eurostat in English, German, and French.


##<a name="obj.dsd"></a> data structure definition (dsd) object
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


## <a name="obj.tbl"></a> table (tbl) object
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
* The `fixDims` is the subset of `dimensions` (in the [dsd object](#obj.dsd)), for which the values were fixed when initialising the table. The values they were given is stored in the `fixDimFilter`.
* The `varDims` is the subset of `dimensions` (in the [dsd object](#obj.dsd)), for which the values were _not_ fixed when initialising the table. The values must be specified whenever fetching data.
* The `fields` is the subset of `concepts` (in the [dsd object](#obj.dsd)) for which the values were _not_ fixed when initialising the table. It are the fields that are actually stored in the database (as compared to `concepts`, which are all fields that might be returned by the Eurostat API).

## Example

For a sample use of these methods, see this [[short|Example]] or this [[elaborate|Elaborate example]] example.