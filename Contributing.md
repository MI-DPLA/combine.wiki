## Contributing to Combine


### Background

Original development for Combine was primarily at [Wayne State University Library](https://library.wayne.edu/), as part of the [Michigan State DPLA Service Hub](http://michiganservicehub.org/).  Early additional contributions came from University of Michigan as well.

Combine was designed to fill a niche in the metadata aggregation domain, particularly for ingest to DPLA, with the initial design inspired by, and actually leveraging code from, [DPLA's Ingestion 3 engine](https://github.com/dpla/ingestion3).  This was the impetus for performing most data processing with Spark, and Django as a platform for the webapp as it python plays nice with Spark.


### Contributing

All contributions are warmly welcomed!  Be it with issues, suggestions, or code pull requests.  This includes anything from small bug fixes to large, sweeping architectual suggestions/PRs.

We took inspiration, also, from OpenRefine (formerly Google Refine).  OpenRefine is strange software, with some rough edges, occassionaly spotty documentation, and functionality varied greatly in early versions.  But when it's right for the task at hand, it's exceptionally helpful, and enjoyable to use to boot, which is our goal with Combine as well.  Equally eager to refine and improve components already in place, as to explore new inputs, outputs, or ways in which Combine can support metadata aggregation and analysis.

### Workflow

Currently, the workflow is to:

  * work from task appropriate branches, e.g. `improvemapping` or `fixxmlharvest`
  * when changes look good, merge to `dev` branch
  * in preparation for release, merge `dev` to `master`
    * ideally, `master` branch will always be buildable and represent most "up-to-date" version of Combine
  * [release tagged release](https://github.com/WSULib/combine/wiki/Release-Conventions) with version, e.g. `v0.9`
