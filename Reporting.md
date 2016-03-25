The following article outlines the current reporting process. It describes the method by which production data is accessed for reporting and decision support.

## Data Architecture and Usage

Currently at its core, the CIMS is a simple form-based data collection system. As described in the [[Background]] section, there are two major types of forms: core and extended. While these two types of forms are eventually interpreted differently by the system, they begin as simple XML forms submitted from a mobile device. Each form ends up as one or more database records. The reporting process currently centers around extraction and transformation of these initial database records.

Because these records are created by ODK Aggregate when forms are submitted by the mobile devices, reporting is currently based directly on the ODK database tables. While this process is likely to change as the system develops, it currently amounts to [some simple SQL queries](https://github.com/cims-bioko/reporting/blob/master/dumps/extract-queries.sql).

### The Databases

The production CIMS server hosts a single MySQL server that houses multiple databases. They are shown in the diagram below, grouped into three categories based on their purpose.

![System Diagram](http://cims-bioko.github.io/images/production-databases.svg)

#### Production Data

The three databases labeled 'Production Data' in the diagram are the ones critical for _running the CIMS_. The databases are owned and managed by the applications comprising the CIMS, [[as described in the background section|Background#the-server]]. Each of them correspond to an application:

* openhds - used by OpenHDS (web application)
* odk_prod - used by ODK Aggregate (web application)
* mirthdb - used by Mirth Connect service (integration service/web application)

Of the three, only the first two, openhds and odk_prod, are relevant for reporting purposes. The tables in mirthdb are unlikely to be useful since they contain no new domain-related information. The only domain information housed in mirthdb are XML messages, which are simply transformed records from key tables in the odk_prod database. It is unlikely you would use the domain information in mirthdb when reporting because the original tables are easier to work using SQL. When and how to use the remaining databases for reporting follows.

##### The 'odk_prod' Database

As stated above, this database serves as storage for the ODK Aggregate application. As one would expect, based on ODK's orientation towards form-based mobile data collection, it houses information related to form definitions and form submissions. When considering whether an odk_prod table might contain information useful for reporting, you will want to be aware of the following [details of Aggregate's database structure](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Database-Structure#details):

* Tables starting with an underscore '_' are useful only for Aggregate's internal functions
* Tables with uppercase names are generated from form definitions and contain form data. Of these:
  * Tables with names matching `<form-id>_CORE` are generated from form definitions with id matching `<form-id>`
  * `<form-id>_CORE` tables contain values to non-repeat questions from the form
  * Additional tables with names matching `<form-id>_<question-id>` are generated for repeat questions

As forms are added to Aggregate, more tables will appear in the database. When deciding whether to use one of these tables for reporting, you should consider the following:

* Tables for OpenHDS [[core demographic forms|Background#core-demographic-form]] are unlikely to be as useful as the corresponding table in OpenHDS (use openhds.location rather than the form data from odk_prod.LOCATION_CORE). Records from these tables are picked up by mirth and sent to openhds where they are validated and incorporated into the demographic database.
* Tables for other forms, including OpenHDS [[extended forms|Background#core-demographic-form]], are likely to be useful for reporting. Unlike the tables for the core forms, data from these is not integrated into the demographic database.

It is worth noting that directly querying the database tables is not the only (or even the desired) way of accessing submitted form data. The Aggregate web application provides functionality for downloading submitted data using a web browser, as well as the ability to configure certain forms to publish submissions to another web service.

##### The 'openhds' Database

The openhds database serves as storage for the OpenHDS web application. For reporting purposes, data housed here should be considered the reference standard if there is an alternative source. The bulk of the data arrives here through ODK forms submitted from tablets. The tablets also synchronize to this data and use it to pre-fill new ODK forms. Some of those pre-filled forms may feed back into this database (core forms) and some may stop when they arrive at ODK Aggregate (extended). To know whether to look to ODK for raw forms or OpenHDS, you need to know what information is considered as a 'core' part of the CIMS. As of the time of writing, core entities are:

* Individual (use openhds.individual over odk_prod.INDIVIDUAL_CORE)
* Location (use openhds.location over odk_prod.LOCATION_CORE)
* Visit (low quality due to operational use - use openhds.visit over odk_prod.VISIT_CORE)
* Death (currently unused - use openhds.death over odk_prod.DEATH_CORE)
* In/Out-Migration (currently unused - use openhds.*migration over odk_core.*_MIGRATION_CORE)
* Pregnancy Observation/Outcome (low quality due to operational use - use openhds.pregnancy* over odk_prod.PREGNANCY_*_CORE)




