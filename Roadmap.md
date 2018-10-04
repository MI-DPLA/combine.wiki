## Docket
  * re-introduce global search
  * most/all Record tables powered by ElasticSearch, not Mongo
  * update quickstart, bootstrap demo data  
  * publish routes limited by Organization [#249](https://github.com/WSULib/combine/issues/249)
  * more robust background tasks, e.g. Celery [#184](https://github.com/WSULib/combine/issues/184)
  * scripted harvesting
  * spreadsheet / tabular harvesting
  * unit testing [#306](https://github.com/WSULib/combine/issues/306)
  * better progress reporting for Jobs in GUI
  
## [v0.4](https://github.com/WSULib/combine/milestone/2)

## [v0.3](https://github.com/WSULib/combine/milestone/1)
  * automatically handle Livy sessions [#243](https://github.com/WSULib/combine/issues/243), [#296](https://github.com/WSULib/combine/issues/296), [#304](https://github.com/WSULib/combine/issues/304), [#305](https://github.com/WSULib/combine/issues/305) 
  * improved Livy Job stopping/deleting [#248](https://github.com/WSULib/combine/issues/248)
  * some Livy / Spark tuning via Combine settings
  * XML Schema (XSD) validation, [#289](https://github.com/WSULib/combine/issues/289)
  * filter each input job separately, [#294](https://github.com/WSULib/combine/issues/294)
  * ability to clone Jobs [#307](https://github.com/WSULib/combine/issues/307)
  * include downstream Jobs during move, delete, rerun, and clone Jobs
  * improve responsiveness of validation and record counts [#308](https://github.com/WSULib/combine/issues/308)
  * **Upgrading to v0.3**
    * update all static files by running `./manage.py collectstatic` from `/opt/combine`
    * bump `wait_timeout` and `interactive_timeout` in `/etc/mysql/my.cnf` to max value of `31536000`
    * add redirect to nginx configuration, `rewrite ^/$ /combine redirect;` to file `/etc/nginx/sites-available/combine`

## v0.2 [(released)](https://github.com/WSULib/combine/releases/tag/v0.2)
  * re-run Job(s), supporting pipelines
    * editable job parameters for re-runs
  * static harvests accept .zip files

## v0.1 [(released)](https://github.com/WSULib/combine/releases/tag/v0.1)
  * first release