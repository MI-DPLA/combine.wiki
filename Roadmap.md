## Docket
  * re-introduce global search
  * most/all Record tables powered by ElasticSearch, not Mongo  
  * publish routes limited by Organization [#249](https://github.com/WSULib/combine/issues/249)
  * scripted harvesting  
  * better progress reporting for Jobs in GUI
  * unit testing [#306](https://github.com/WSULib/combine/issues/306)
  * improved OAI Harvest interface
  * update quickstart, bootstrap demo data

## v0.5
  * spreadsheet / tabular harvesting

### v0.5 - upgrade notes

To support some of the conversion work between XML, CSV, and JSON required for spreadsheet/tabular exporting and harvesting in `v0.5`, upgrading Spark from `2.1.0` to `2.3.2` is required, and the associated related updates.  

Required changes for Spark upgrade include:
  * updating Spark installation at `/opt/spark` to version `2.3.2`
  * updating `/opt/spark/conf/spark-defaults.conf` to bump MongoConnector to `org.mongodb.spark:mongo-spark-connector_2.11:2.3.1`

Updated es2csv to [WSUlib fork](https://github.com/WSULib/es2csv) that introduces optional "kibana style" delimiter:
```
# issued from anywhere
# "sudo" is important here, as this installs to base OS python instance (2.7.x)
sudo pip install --upgrade git+https://github.com/WSULib/es2csv.git
```

Upload XML2kvp to Spark context:
  * Update Livy conf to include `/opt/combine/spark` as allowed upload directory, read as such:
```
livy.file.local-dir-whitelist = /opt/ingestion3/target/scala-2.11/,/opt/combine/core/spark/,/opt/combine/core/,/usr/share/java/
```
  * include `xml2kvp.py` in uploaded files by updating `localsettings.py`:
```
'file://%s/core/spark/console.py' % COMBINE_INSTALL_PATH.rstrip('/'),
```

Might need some example/demo XML2kvp config JSON:
```
{"include_all_attributes":true,"include_sibling_id":true,"include_xml_prop":true,"multivalue_delim":"|","node_delim":"___","ns_prefix_delim":"|","remove_ns_prefix":false,"skip_attribute_ns_declarations":true,"skip_repeating_values":false,"skip_root":false,"nsmap":{"oai_dc":"http://www.openarchives.org/OAI/2.0/oai_dc/","xsi":"http://www.w3.org/2001/XMLSchema-instance","dc":"http://purl.org/dc/elements/1.1/","mods":"http://www.loc.gov/mods/v3"}}
```

## [v0.4](https://github.com/WSULib/combine/milestone/2)
  * introduce `COMBINE_VERSION` to Jobs, exports, and Django app
    * management `update` command with version specific update code snippets
  * [support multiple, chained, ordered Transformations](https://github.com/WSULib/combine/issues/348)
  * multiple, ordered transformations for Transform job [#348](https://github.com/WSULib/combine/issues/348)  

## v0.3.3
  * bug fixes for State Export/Import
  * management Combine `update` command 

## v0.3.2
  * ability to export/import state [#132](https://github.com/WSULib/combine/issues/132)

## v0.3.1
  * bug fixes from django-background-tasks to celery transition
  * fix for new jobs with validations run not showing validation results
  * fix for new validations run, removing all others
  * improve combine git branch/tag for GUI
  * adding generic metadataPrefix to OAI-PMH compliance
  * ability to add/remove input Jobs [#325](https://github.com/WSULib/combine/issues/325)
  * handle more static upload types [#324](https://github.com/WSULib/combine/issues/324)

## [v0.3](https://github.com/WSULib/combine/milestone/1) [(released)](https://github.com/WSULib/combine/releases/tag/v0.3)
  * more robust background tasks, e.g. Celery [#184](https://github.com/WSULib/combine/issues/184)
  * automatically handle Livy sessions [#243](https://github.com/WSULib/combine/issues/243), [#296](https://github.com/WSULib/combine/issues/296), [#304](https://github.com/WSULib/combine/issues/304), [#305](https://github.com/WSULib/combine/issues/305) 
  * improved Livy Job stopping/deleting [#248](https://github.com/WSULib/combine/issues/248)
  * some Livy / Spark tuning via Combine settings
  * XML Schema (XSD) validation, [#289](https://github.com/WSULib/combine/issues/289)
  * filter each input job separately, [#294](https://github.com/WSULib/combine/issues/294)
  * ability to clone Jobs [#307](https://github.com/WSULib/combine/issues/307)
  * include downstream Jobs during move, delete, rerun, and clone Jobs
  * improve responsiveness of validation and record counts [#308](https://github.com/WSULib/combine/issues/308)

## v0.2 [(released)](https://github.com/WSULib/combine/releases/tag/v0.2)
  * re-run Job(s), supporting pipelines
    * editable job parameters for re-runs
  * static harvests accept .zip files

## v0.1 [(released)](https://github.com/WSULib/combine/releases/tag/v0.1)
  * first release