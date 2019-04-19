***

**Note:** This roadmap has been deprecated in favor of a `CHANGELOG.md` file at the repository root.  All future notes will added there, and this kept for what is below.

***

## Docket
  * most/all Record tables powered by ElasticSearch, not Mongo  
  * scripted harvesting  
  * better progress reporting for Jobs in GUI
  * unit testing [#306](https://github.com/WSULib/combine/issues/306)
  * improved OAI Harvest interface

## v0.8
  * re-introduce global search
  * update QuickStart docs, bootstrap with demo data?

## v0.7
  * introduce Published Subsets

## v0.6
  * [exporting/publishing records to S3](https://github.com/WSULib/combine/issues/371)
  * support [Docker deployment of Combine](https://github.com/WSULib/combine-docker)
  * update notes
    * need to add `org.apache.hadoop:hadoop-aws:2.7.3` to `spark-defaults.conf`
    * update `localsettings.py`:
      * add `TARGET_RECORDS_PER_PARTITION`, default `5000`
      * add `MONGO_HOST`, default `127.0.0.1`
      * add `COMBINE_DEPLOYMENT`, default `server`

## v0.5
  * spreadsheet / tabular harvesting
    * requires upgrading Spark version from `2.1.0` to `2.3.2`

## v0.4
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

## v0.3
  * more robust background tasks, e.g. Celery [#184](https://github.com/WSULib/combine/issues/184)
  * automatically handle Livy sessions [#243](https://github.com/WSULib/combine/issues/243), [#296](https://github.com/WSULib/combine/issues/296), [#304](https://github.com/WSULib/combine/issues/304), [#305](https://github.com/WSULib/combine/issues/305) 
  * improved Livy Job stopping/deleting [#248](https://github.com/WSULib/combine/issues/248)
  * some Livy / Spark tuning via Combine settings
  * XML Schema (XSD) validation, [#289](https://github.com/WSULib/combine/issues/289)
  * filter each input job separately, [#294](https://github.com/WSULib/combine/issues/294)
  * ability to clone Jobs [#307](https://github.com/WSULib/combine/issues/307)
  * include downstream Jobs during move, delete, rerun, and clone Jobs
  * improve responsiveness of validation and record counts [#308](https://github.com/WSULib/combine/issues/308)

## v0.2 
  * re-run Job(s), supporting pipelines
    * editable job parameters for re-runs
  * static harvests accept .zip files

## v0.1
  * first release