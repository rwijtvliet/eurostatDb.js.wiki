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

eurostatDb.js provides a module function `eurostatDb()`, with methods used to fetch and return data. Some methods are asynchronous and return a promise (see https://github.com/kriskowal/q), and others are synchronous and return locally stored (i.e., previously fetched) data directly.

### Conventions

#####Method names

As a rule, the methods with 'Q' in their name are asynchronous and return a promise. All other methods are synchronous.

#####Promise functions

All promise methods are resolved with the data that was fetched (what exactly data that is, is mentioned in the method description). If a promise fails, it is rejected with an error. In some cases (where it is mentioned) progress is also reported.

#####Abbreviations and definitions

In this document, the following abbreviations are used:
* df/dfs = dataflow(s): Eurostat data source, accessible through its API.
* dsd/dsds = data structure definition(s): scheme describing how the data from this source is structured.
* tbl/tbls = table(s): internal object in eurostatDb.js module used to hold the fetched data.

### Before all else
Having called and saved `eurostatDb()` into a variable, e.g.
```js
var db = eurostatDb();
```
we can start calling its methods.

#<a name="df"></a> Dataflow

##<a name=".dfsQ"></a> `.dfsQ([filter])`
Asynchronously get dataflow objects (i.e., that describe what data are available from eurostat server).

Arguments: 
* (optional) filter word, or array with filter words, of which dataflow id or dataflow name (en, de, fr) must include >=1 to be saved. If omitted or "": all available on eurostat server.

Return: Q promise to array of [df object](#obj.df)s.


#<a name="dsd"></a> Data structure definition

##<a name=".dsdQ"></a> `.dsdQ(id)`
Fetches, through eurostat server API, data structure definition, for certain dataflow.

Arguments: 
* dataflow id.

Return: Q promise to [dsd object](#obj.dsd).


#<a name="tbl"></a> Table

##<a name=".tblQinit"></a> `.tblQinit(id [, fixDimFilter][, timePeriod])`
Asynchronously (re)initialise table in database to hold data. (Runs [`.dsdQ()`](#.dsdQ) if [dsd object](#obj.dsd) not yet fetched.)

Arguments: 
* dataflow id.
* (optional) fixDimFilter object, describing which dimensions are fixed to which values. Basic scheme: `{dimension: value}`. See [fixDimFilter object](#obj.fixDimFilter) for more information.
* (optional) timePeriod object, describing time period of which to retrieve data. Basic scheme: `{startYear: xxxx, endYear: xxxx}`. Must contain at least one of the properties `startYear` and `endYear`. If omitted: all available years.

Return: Q promise to the [tbl object](#obj.tbl).


##<a name=".tblQ"></a> `.tblQ(id)`
Get promise to table object that was created before (or is still being created) with tblQinit().

Arguments: 
* dataflow id.

Return: Q promise to [tbl object](#obj.tbl).


##<a name=".tblQIds"></a> `.tblQIds()`
Array of dataflow ids for which a table has been created (or is still being created) with tblQinit().

* Arguments: none.

Return: string array of dataflow ids.



#<a name="fetch"></a> Fetching data

##<a name=".dataQ"></a> `.dataQ(id, varDimFilter)`
Asynchronously fetch, through eurostat server API, certain data.

Arguments: 
* dataflow id.
* varDimFilter object, or array of varDimFilter objects, describing which data should be fetched by stating which dimensions are fixed to which values. Basic scheme: `{dimension: value}`. Here, the `value` can also be an array to fetch for multiple values of a dimension, or "" (empty string) to fetch all available values of a dimension. See [varDimFilter object](#obj.varDimFilter ) for more information.
* (optional) prLastOnly boolean value. States if progress callback is called only for most recent dataQ call (false) or for all dataQ calls (true). If omitted: false.

Return: Q promise to recordset with those records that _needed to be fetched in order to complete the data_ described by varDimFilter. So: those records that were not yet in the local database. Recordset is array of objects with `{field: value}` scheme. Progress function available with number of ajax fetches still 'in flight'. See prLastOnly argument.


##<a name=".rstQ"></a> `.rstQ(id, fieldFilter [, orderString][, prLastOnly])`
gets data (record set) from local database after fetching, through eurostat API, any data that might be missing.

Arguments: 
* dataflow id.
* fieldFilter object, describing which records to get. See [fieldFilter object](#obj.fieldFilter ) for more information. Also works with [varDimFilter object](#obj.varDimFilter).
* (optional) order string, e.g. "OBS_VALUE asec" or "GEO asec, TIME desc". "asec" can be omitted. If omitted completely: no ordering (faster).
* (optional) prLastOnly boolean value. States if progress callback is called only for most recent dataQ call (false) or for all dataQ calls (true). If omitted: false.

Return: Q promise to recordset with data described by fieldFilter. Recordset is array of objects with `{field: value}` scheme. Progress function available with number of ajax fetches still 'in flight'. See prLastOnly argument.


##<a name=".rst"></a> `.rst(id, fieldFilter [, orderString])`
Synchronously get data from local database.

Arguments: 
* dataflow id.
* fieldFilter object, describing which records to get. See [fieldFilter object](#obj.fieldFilter) for more information. Also works with [varDimFilter object](#obj.varDimFilter).
* (optional) order string, e.g. "OBS_VALUE asec" or "GEO asec, TIME desc". "asec" can be omitted. If omitted completely: no ordering (faster).

Return: recordset with data described by fieldFilter. Recordset is array of objects with `{field: value}` scheme. 

NB: `.rst()` is a synchronous function. If some of the desired data is available from API, but not fetched yet, `.rst()` does not wait to retrieve those data. If this behaviour is unwanted, use [`.rstQ()`](#.rstQ) instead.







**********************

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

***************





#<a name="obj"></a> eurostatDb's objects
What follows is a description of the objects that are used by eurostatDb.js.

##<a name="obj.df"></a> dataflow (df) object
Gives description of dataflow.

```js
{
   id: "dataflowId",
   names: ["nameEn", "nameDe", "nameFr"]
}
```
* Names are provided by Eurostat in English, German, and French.


##<a name="obj.dsd"></a> data structure definition (dsd) object
Describes how the data of a dataflow is structured.

```js 
{
    id: "dataflowId",
    concepts: ["field", ...],
    dimensions: ["field", ...],
    codelists: [
        {
            fldName: "fieldname",
            codes: [{id: "codeId", name:"codeName"}, ...]
        }, 
        ... 
    ],
    codes: function, //see below
    codeIds: function, //see below
    codeDict: function //see below
}
```
* The `dimensions` are the fields for which values must be given in order to uniquely specify a data point in this dataflow.
* The `concepts` are the fields that are returned by the Eurostat API. These are the `dimensions`, the value, and possibly some flags or remarks describing the quality of the data.
* The `codelists` show which values are possible for each of the `dimensions` and for most of the `concepts`.

Furthermore the functions 
### `.codes(fieldName)`
Codes array for a certain field.

Arguments: 
* name of field(/concepts/dimension) of which the list of possible codes is wanted.

Return: array with code objects, i.e., `[{id:"codeId1", name:"codeName1"}, {id:"codeId2", name:"codeName2"}, ...]`.

### <a name="codeIds"></a> `.codeIds(fieldName)`
Code ids for a certain field.

Arguments: 
* name of field(/concepts/dimension) of which the list of possible codes is wanted.

Return: array with code ids, i.e., `["codeId1", "codeId2", ...]`.

### `.codeDict([fieldName])`
Dictionary object with codes, and their names, that can be used/found for certain field.

Arguments: 
* (optional) name of field(/concept/dimension) of which the list of possible codes is wanted. If omitted: for all fieldnames.

Return: if fieldname specified: object with `{id: name}` scheme, for each code in the field's codes array.
If fieldname omitted: object with scheme `{fieldName: {id: name}}`, for each fieldname in the codelists-array.
  


## <a name="obj.tbl"></a> table (tbl) object
Holds the fetched data and its description.

```js 
{
    id: "dataflowId",
    dsd: <<dsd object, see above>>,
    fixDims: ["field", ...],
    fixDimFilter: {field1:"value1", field2:"value2", ...}, 
    varDims: ["field", ...],
    fields: ["field", ...],
    fieldsInput: ["field", ...], //subset of .fields, containing the fields that uniquely specify a datapoint.
    fieldsOutput: ["field", ...], //subset of .fields, containing the remaining fields, which specify the observation ('value') for that datapoint.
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
    field1: "value1",
    field2: "value2",
    ...
}
```
Allowed properties and values:
* The keys must be present in (and a subset of) the `dimensions` array of the [dsd object](#obj.dsd).
* Each key must have a non-empty string value. Arrays, as to specify multiple values, are not allowed.
* The values must be one of those shown in the code list of the dimension, also see the dsd object.

For example, `{AGE: "TOTAL", FREQ: "A"}` is a valid `fixDimFilter` object for a table that is to hold data from a dataflow having (among others) the dimensions "AGE" and "FREQ", such as "demo_pjan" that is used in our [[examples|Elaborate example]]. `{AGE: ["Y1", "Y2"], FREQ: "A"}` and `{AGE: "", FREQ: "A"}` are invalid `fixDimFilter` objects.



##<a name="obj.varDimFilter"></a> `varDimFilter` object
Used when fetching a certain bulk of data with the [`.dataQ()`](#.dataQ) method. During table initialisation, not all `dimensions` of the [dsd object](#obj.dsd) are fixed. The remaining "variable" dimensions are accessible as a property of the [table object](#obj.tbl), `.tbl.varDims`. For these variable dimensions, the `varDimFilter` object specifies, for which values of the variable dimensions, data must be fetched.
```js 
{
    field1: "value1",
    field2: ["value2a", "value2b", ...]
    field3: "",
    ...
}
```
Allowed properties and values:
* All of the dimensions in the `varDims` array of the [tbl object](#obj.tbl) must be present as keys.
* Each value must be  
    - a non-empty string (`field1` above), if only data for one value of that dimension should be fetched,
    - an array of strings (`field2` above), if data for >1 value of that dimension should be fetched, or
    - an empty string (`field3` above), if data for all values of that dimension should be fetched.
* The values must be one of those shown in the code list of the dimension, see the [dsd object](#obj.dsd).

For example, `{GEO: "NL", SEX: "T"}`, `{GEO: "NL", SEX: ""}`, `{GEO: "NL", SEX: ["M", "F"]}`, and `{GEO: ["NL", "BE", "LU"], SEX: ["M", "F"]}` are all valid `varDimFilter` objects for a table that has variable dimensions `.varDims() = ["GEO", "SEX"]`, such as "demo_pjan" as used in our [[examples|Elaborate example]]. 



##<a name="obj.fieldFilter"></a> `fieldFilter` object
Used when defining which recordset with data is wanted with the [`.rstQ()`](#.rstQ) or [`.rst()`](#.Rst) method. This object is closely related to the [`varDimFilter`](#obj.varDimFilter) and will in practice often be identical. It has some additional freedoms though.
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
* Each non-empty string value must be one of those shown in the code list of the dimension, see the [dsd object](#obj.dsd).

If the recordset ought to contain all values for a certain variable dimension, it is possible to leave out this key and value from the `fieldFilter`, instead of putting an empty string. This is not recommended, however, as it obscures to the user the amount of records that might be returned. 

When using [`.rstQ()`](#.rstQ), it is recommended to use a "query object" only on the `OBS_VALUE`, `OBS_STATUS`, and/or `OBS_FLAG` fields (or more generally, on the `fields` that are not in `varDims`). Reason is that a query is done on the data _after_ it is fetched. If a query object is present on a `varDims` field, data is fetched for **all** values of this dimension, in order not to miss any data. And this is potentially a large data set.

Note that this issue is not present when first using [`.dataQ()`](#.dataQ) to fetch specified data and then using [`.rst()`](#.rst) to get the recordset, because `.dataQ()` only accepts a [`varDimFilter`](#obj.varDimFilter) object - which does not accept query objects as property values - and `.rst()` only works on the local data and does not need to fetch any data.

For example, `{GEO: "NL", SEX: "T"}`, `{GEO: "NL", SEX: "T", OBS_VALUE:{gt:16e6}}`, `{GEO: ["BE", "NL", "LU"], SEX: "T", OBS_FLAG:"f"}`, and `{GEO: "", SEX: "", OBS_FLAG:{isString:true}` are all valid `fieldFilter` objects in our [[examples|Elaborate example]]. Note also that while the last one may not yield a great number of records, it does need to _fetch_ many records in order to run the query against.


## Examples

For a sample use of these methods, see this [[short|Example]] or this [[elaborate|Elaborate example]] example.