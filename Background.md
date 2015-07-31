The following is a general overview of the CIMS Bioko system. It is intended as a brief introduction to the system, its function and its high-level structure. It is not intended as a comprehensive usage or development guide, but to provide the necessary background for understanding them.

## Purpose

What is the CIMS for? Currently, the CIMS is a suite of modified, extended and integrated software packages to effectively allow field workers to collect data on Android-based tablets without internet connections. Collected data is ultimately submitted to a server, where it is transformed and loaded into relational database tables, where each form is converted into one or more database records. These records are then used by the team for a variety of purposes depending on the campaign. Currently, the data is used mostly for reporting. However, in the future, the data will likely be used as input into automated communication with members of the population.

## Data Concepts

The system is built around two distinct sets of information: demographic and extended data. Currently, these two data sets are treated very differently by the system. Core demographic data is information about who is living where for how long and their relationships; it comprises the basic demographics of the region. It is collected, much like extended data, by field workers using specific forms on the tablet. However, unlike extended data, the core demographic forms undergo post-processing to create a structured database that is synchronized back to tablets to support subsequent data entry. In contrast, extended data forms do not undergo any post-processing on submission. They can not effect the basic demographic information, but may use demographic data during data entry.

## Data Collection Life Cycle

The typical life cycle of a form depends on whether it a core demographic form or an extended form. The following attempts to outline the process for each.

### Core Demographic Form

Core demographic forms are tightly coupled to the nearly the entire CIMS system. Because of this fact, changing the demographic forms will likely require changes to nearly every module of the system. The typical life cycle of a demographic form is as follows:

1. A form instance is created on the tablet, possibly related to or pre-filled using local demographic data
2. The created instance is submitted to the server, creating a database record
3. The record is picked up by the mirth service which delivers it to the demographic surveillance component (OpenHDS)
4. The record is validated, processed and ultimately incorporated into the core demographic data
5. Periodically, an administrator runs a task on the demographic surveillance system that converts all demographic data into a format usable to synchronize with the tablets
6. Periodically, a field worker with supervisor access runs a synchronization process on the tablet to update its local demographic database
7. The cycle repeats by starting back at item 1 above

### Extended Form

In contrast to the demographic forms, extended forms are loosely coupled to the CIMS system. Most of the system is unaware of the specifics of these forms, meaning that changing them will not usually require changes to every part of the system. The typical life cycle of an extended form is:

1. A form instance is created on the tablet, possibly related to or pre-filled using local demographic data
2. The created instance is submitted to the server, creating a database record

As you can see, the life cycle for an extended form is much simpler than a demographic form. The data collected never makes its way back to the tablet, so it can not be used to assist in subsequent data entry automatically.

## The System

CIMS Bioko is comprised of multiple software applications integrated to appear as one system. The high-level structure and responsibilities of its various components are described here.

The following diagram outlines how the major pieces of the CIMS Bioko system are connected.

![System Diagram](http://cims-bioko.github.io/images/openhds-system-diagram.svg) 

### The Server

On the server-side, CIMS Bioko is made up of three pieces of software:

* OpenHDS Server
* ODK Aggregate
* Mirth

#### OpenHDS Server

OpenHDS Server is responsible for tracking demographic data (individuals, locations, etc.) and responding to requests from the OpenHDS Tablet application for validating supervisor logins and demographic data synchronization. Its primary responsibility is handling core form data from the tablets, delivered indirectly through Mirth, to maintain a demographic database. This database is ultimately used, using a manual synchronization process to the OpenHDS Tablet application, to assist during the data entry process.

#### ODK Aggregate

ODK Aggregate is responsible for hosting data entry forms used for data collection on the tablet. All form definitions, core and extended, are uploaded by an administrator during deployment of the CIMS Bioko system. The form definitions are downloaded from Aggregate to the tablet and form instances (completed forms) are uploaded to Aggregate from the tablet. Aggregate creates one or more database tables for each form and uploaded forms instances are inserted as records in the table. Depending on whether the form definition is core or extended, the records are either routed to Mirth or used directly for reporting purposes.

#### Mirth

Mirth is essentially a tool for systems integration. In the CIMS Bioko system, it is employed to deliver core form data uploaded to ODK Aggregate to the demographic system, OpenHDS Server. It does this by periodically polling the ODK Aggregate database tables corresponding to the core form definitions. Newly uploaded records are identified, marked, transformed into XML and delivered to OpenHDS where they are processed and incorporated into the core demographic database.

### The Tablet

On the tablet, CIMS Bioko is primarily comprised of two applications:

* OpenHDS Tablet
* ODK Collect

#### OpenHDS Tablet

The OpenHDS Tablet application is the primary interface used by CIMS Bioko users. It is used both by supervisors and field workers to and perform administrative tasks and form data entry respectively. The application is essentially a convenient interface for launching forms in ODK Collect, pre-filled with data based on a location hierarchy. It communicates with OpenHDS Server for supervisor authentication, and for synchronizing core demographic data used for field worker authentication and pre-filling forms.

#### ODK Collect

The ODK Collect application is what handles all form data entry and form download/upload tasks. It is invoked by OpenHDS Tablet for certain activities, making it appear to be part of a single application. It only communicates with ODK Aggregate and has no awareness of the OpenHDS Tablet or Server applications.