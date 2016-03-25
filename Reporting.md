The following article outlines the current reporting process. It describes the method by which production data is accessed for reporting and decision support.

## Data Architecture and Usage

Currently at its core, the CIMS is a simple form-based data collection system. As described in the [[Background]] section, there are two major types of forms: core and extended. While these two types of forms are eventually interpreted differently by the system, they begin as simple XML forms submitted from a mobile device. Each form ends up as one or more database records. The reporting process currently centers around extraction and transformation of these initial database records.

Because these records are created by ODK Aggregate when forms are submitted by the mobile devices, reporting is currently based directly on the ODK database tables. While this process is likely to change as the system develops, it currently amounts to [some simple SQL queries](https://github.com/cims-bioko/reporting/blob/master/dumps/extract-queries.sql).

### The Databases

![System Diagram](http://cims-bioko.github.io/images/production-databases.svg) 