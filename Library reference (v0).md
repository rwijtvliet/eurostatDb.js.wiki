Description of methods and objects for v0 of eurostatDb.js

Table of contents:

* Introduction [>>](#intro)
* Methods concerning dataflows [>>] (#df)
    - `.fetchDfs()`: prepares dataflow objects that describe what data are available from eurostat server. [>>](#.fetchdfs)
    - `.df()`: gets [df object](#obj.df). [>>](#.df)
    - `.dfNames()`: dataflow names for which description has been fetched. [>>](#.dfnames)
* Methods concerning data structure definitions [>>] (#dsd)
    - `.fetchDsd()`: fetches data structure definition for certain dataflow. [>>](#.fetchdsd)
    - `.dsd()`: gets [dsd object] (#obj.dsd) [>>](#.dsd)
    - `.dsdNames()`: dataflow names for which dsd has been fetched. [>>](#.dsdnames)
    - `.dimensions()`: dimensions for a certain dataflow. [>>](#.dimensions)
    - `.codelistDict()`: dictionary object with codes, and their description, that can be used/found for certain field. [>>](#.codelistdict)
* Methods concerning tables [>>] (#tbl)
    - `.initTable()`: (re)initialises table in database to hold data. [>>](#.inittable)
    - `.tbl()`: gets [tbl object](#obj.tbl). [>>](#.tbl)
    - `.tblNames()`: dataflow names for which tbl has been initialised. [>>](#.tblnames)
    - `.varDims()`: variable dimensions for a certain table. [>>](#.vardims)
    - `.fixDims()`: fixed dimensions for a certain table. [>>](#.fixdims)
    - `.fixDimFilter()`: fixed dimensions, and their values, for a certain table. [>>](#.fixdimfilter)
* Methods concerning fetching data [>>] (#fetch)
    - `.fetchData()`: fetches certain data. [>>](#.fetchdata)
    - `.getRst()`: gets data (record set) from local database. [>>](#.getrst)
    - `.fetchRst()`: gets data (record set) from local database after fetching any data that might be missing. [>>](#.fetchrst)
* eurostatDb's internal objects [>>](#obj)
    - df object [>>](#obj.df)
    - dsd object [>>](#obj.dsd)
    - tbl object [>>](#obj.tbl)
* Objects that are arguments into methods. [>>](#argobj)
    - fixDimFilter object [>>](#obj.fixDimFilter)
    - varDimFilter object [>>](#obj.varDimFilter)
    - fieldFilter object [>>](#obj.fieldFilter)

#<a name="intro"></a> Introduction

eurostatDb.js provides a module function `eurostatDb()`, with methods used to fetch and return data. Some methods are asynchronous and rely on a callback function, and others are synchronous and return locally stored (i.e., previously fetched) data directly.

### Conventions

#####Method names

As a rule, the methods with names starting with 'fetch' are asynchronous and require a callback function. The method `initTable()` also requires a callback, as it depends on `fetchDsd()`. All other methods are synchronous.

#####Callback functions

All callback functions in this library take 2 arguments: an error object (if an error occurred; `null` otherwise), and the data that was fetched.

#####Abbreviations and definitions

In this document, the following abbreviations are used:
* df = dataflow: Eurostat data source, accessible through its API.
* dsd = data structure definition: scheme describing how the data from this source is structured.
* tbl = table: internal object in eurostatDb.js module used to hold the fetched data.

### Before all else
Having called and saved `eurostatDb()` into a variable, e.g.
```js
var db = eurostatDb();
```
we can start calling its methods.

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
* (optional) fixDimFilter object, describing which dimensions are fixed to which values. Basic scheme: `{dimension: value}`. See [fixDimFilter object](#obj.fixDimFilter) for more information.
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

Return: clone of [fixDimFilter object](#obj.fixDimFilter), describing which dimensions are fixed to which values. Basic scheme: {dimension: value}. This is the object that was passed when initialising the table (see [`.initTable()`](#.inittable)).



#<a name="fetch"></a> Fetching data

##<a name=".fetchdata"></a> `.fetchData(name, varDimFilter [, callback])`
Fetches certain data, through eurostat server API.

Arguments: 
* dataflow name.
* varDimFilter object, describing which dimensions are fixed to which values. Basic scheme: `{dimension: value}`. Here, the `value` can also be an array to fetch for multiple values of a dimension, or "" (empty string) to fetch all available values of a dimension. See [varDimFilter object](#obj.varDimFilter ) for more information.
* (optional) callback function called when ALL data is available, with as argument the error object (if applicable) and the records that were fetched to complete the data.

Return: eurostatDb module itself.

##<a name=".getrst"></a> `.getRst(name, fieldFilter [, orderString])`
Gets data (record set) from local database.

Arguments: 
* dataflow name.
* fieldFilter object, describing which records to get. See [fieldFilter object](#obj.fieldFilter ) for more information.
* (optional) order string, e.g. "OBS_VALUE asec" or "TIME desc". If omitted: ordered by ascending TIME field value.

Return: array with records; each record is object with scheme `{field: value}`.

NB: `.getRst()` is a synchronous function. If data is available from API, but not fetched yet, `.getRst()` does not wait to retrieve those data.


##<a name=".fetchrst"></a> `.fetchRst(name, fieldFilter [, orderString][, callback])`
gets data (record set) from local database after fetching, through eurostat API, any data that might be missing.

Arguments: 
* dataflow name.
* fieldFilter object, describing which records to get. See [fieldFilter object](#obj.fieldFilter ) for more information.
* (optional) order string, e.g. "OBS_VALUE asec" or "TIME desc". If omitted: ordered by ascending TIME field value.
* (optional) callback function called after all data is available, with as argument the error object (if applicable) and the record set. The record set is an array with records; each record is object with scheme `{field: value}`.

Return: eurostatDb module itself.



#<a name="obj"></a> eurostatDb's internal objects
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


#<a name="argobj"></a> Objects that are arguments into methods
Definitions of the objects that must be passed as arguments into several methods.

##<a name="obj.fixDimFilter"></a> `fixDimFilter` object
Used when initialising a table (see [`.initTable()`](#.inittable)). Defines which of the `dimensions` of the [dsd object](#obj.dsd) are to be "fixed" to a certain value. It also defines what that value is. The object is afterwards accessible as a property of the table object (`.tbl().fixDimFilter`) or through its dedicated method ([`.fixDimFilter()`](#.fixdimfilter)). The dimensions in the `fixDimFilter` are no longer saved for each record that is fetched, as their value is always the same.
```js 
{
    fixdim1: "value1",
    fixdim2: "value2",
    ...
}
```
Allowed properties and values:
* The keys must be present in (and a subset of) the `dimensions` array of the [dsd object](#obj.dsd).
* Each key must have a non-empty string value. Arrays, as to specify multiple values, are not allowed.
* The values must be one of those shown in the code list of the dimension, see [`.codelistDict()`](#.codelistdict).

For example, `{AGE: "TOTAL", FREQ: "A"}` is a valid `fixDimFilter` object for a table that is to hold data from a dataflow having (among others) the dimensions "AGE" and "FREQ", such as "demo_pjan" that is used in our [[examples|Elaborate example]]. `{AGE: ["Y1", "Y2"], FREQ: "A"}` and `{AGE: "", FREQ: "A"}` are invalid `fixDimFilter` objects.



##<a name="obj.varDimFilter"></a> `varDimFilter` object
Used when fetching a certain bulk of data with the [`.fetchData()`](#.fetchdata) method. During table initialisation, not all `dimensions` of the [dsd object](#obj.dsd) are fixed. The remaining "variable" dimensions are accessible as a property of the table object (`.tbl().varDims`) or through its dedicated method ([`.varDims()`](#.vardims)). For these variable dimensions, the `varDimFilter` object specifies, for which values of the variable dimensions, data must be fetched.
```js 
{
    vardim1: "value1",
    vardim2: ["value2a", "value2b", ...]
    vardim3: "",
    ...
}
```
Allowed properties and values:
* All of the dimensions in the `varDims` array of the [tbl object](#obj.tbl) must be present as keys.
* Each value must be  
    - a non-empty string (`vardim1` above), if only data for one value of that dimension should be fetched,
    - an array of strings (`vardim2` above), if data for >1 value of that dimension should be fetched, or
    - an empty string (`vardim3` above), if data for all values of that dimension should be fetched.
* Each non-empty string value must be one of those shown in the code list of the dimension, see [`.codelistDict()`](#.codelistdict).

For example, `{GEO: "NL", SEX: "T"}`, `{GEO: "NL", SEX: ""}`, `{GEO: "NL", SEX: ["M", "F"]}`, and `{GEO: ["NL", "BE", "LU"], SEX: ["M", "F"]}` are all valid `varDimFilter` objects for a table that has variable dimensions `.varDims() = ["GEO", "SEX"]`, such as "demo_pjan" as used in our [[examples|Elaborate example]]. 



##<a name="obj.fieldFilter"></a> `fieldFilter` object
Used when defining which recordset with data is wanted with the [`.fetchRst()`](#.fetchrst) or [`.getRst()`](#.getrst) method. This object is closely related to the [`varDimFilter`](#obj.varDimFilter) and will in practice often be identical. It has some additional freedoms though.
```js 
{
    field1: "value1",
    field2: ["value2a", "value2b", ...]
    field3: "",
    field4: {operator: value},
    ...
}
```
Allowed values:
* All of the dimensions in the `varDims` array of the [tbl object](#obj.tbl) must be present as keys. (see note below)
* All of the fields in the `fields` array of the [tbl object](#obj.tbl) **may** be present as keys.
* Each value must be  
    - a non-empty string (`field1` above), if only data for one value of that dimension should be fetched,
    - an array of strings (`field2` above), if data for >1 value of that dimension should be fetched,
    - an empty string (`field3` above), if data for all values of that dimension should be fetched, or
    - a query object (`field4` above), if comparisons must be made. Possible values for "operator" are "gt", "gte", "lt", "lte" (>, >=, <, <=) to compare numeric values, or "left", "leftnocase", ... to compare string values. For a complete description, see [here](http://www.taffydb.com/writingqueries).
* Each non-empty string value must be one of those shown in the code list of the dimension, see [`.codelistDict()`](#.codelistdict).

If the recordset ought to contain all values for a certain variable dimension, it is possible to leave out this key and value from the `fieldFilter`, instead of putting an empty string. This is not recommended, however, as it obscures to the user the amount of records that might be returned. 

When using [`.fetchRst()`](#.fetchrst), it is recommended to use a "query object" only on the `OBS_VALUE`, `OBS_STATUS`, and/or `OBS_FLAG` fields (or more generally, on the `fields` that are not in `varDims`). Reason is that a query is done on the data _after_ it is fetched. If a query object is present on a `varDims` field, data is fetched for **all** values of this dimension, which is potentially a large set.

Note that this issue is not present when first using [`.fetchData()`](#.fetchdata) to fetch specified data and then using [`.getRst()`](#.getrst) to get the recordset, because `.fetchData()` only accepts a [`varDimFilter`](#obj.varDimFilter) object - which does not accept query objects as property values - and `.getRst()` only works on the local data and does not need to fetch any data.

For example, `{GEO: "NL", SEX: "T"}`, `{GEO: "NL", SEX: "T", OBS_VALUE:{gt:16e6}}`, `{GEO: ["BE", "NL", "LU"], SEX: "T", OBS_FLAG:"f"}`, and `{GEO: "", SEX: "", OBS_FLAG:{isString:true}` are all valid `fieldFilter` objects in our [[examples|Elaborate example]]. Note also that while the last one may not yield a great number of records, it does need to _fetch_ many records in order to run the query against.


## Examples

For a sample use of these methods, see this [[short|Example]] or this [[elaborate|Elaborate example]] example.