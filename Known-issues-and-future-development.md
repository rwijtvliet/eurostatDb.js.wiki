This page collects known issues and ideas for future development. 

Find anything missing? Let us know!

## dataflow file

eurostatDb.js depends on the file with dataflow names and descriptions, `all_latest_ESTAT_references=none_detail=full.xml`, being located in the `/js` directory. The reason is that Eurostat's API seems to not allow the fetching of this file by ajax call. Therefore, this file must be downloaded manually from its address at [http://www.ec.europa.eu/eurostat/SDMX/diss-web/rest/dataflow/ESTAT/all/latest](http://www.ec.europa.eu/eurostat/SDMX/diss-web/rest/dataflow/ESTAT/all/latest). 
If possible, this should be changed so that the library is not dependent on the presence and location of this file.

## database

eurostatDb.js stores its data internally in a [taffy db](https://github.com/typicaljoe/taffydb). This library is awesome and fast, but it seems to lack the possibility to do more powerful (sql-like) queries and joins, although they seem to be in the works. Depending on needs, it might be necessary to consider using a different database library in the future; let us know if you have any thoughts on this.