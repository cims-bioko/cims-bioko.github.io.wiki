This article is intended as a brief introduction to the system, its function, and its high-level structure. It is not meant to be a comprehensive usage or development guide. It is meant only to provide the necessary background for understanding the fundamentals of the system.

## Purpose

The Campaign Information Management System (CIMS) is a collection of tools to facilitate offline data collection concerning households and individuals.

## Basic Usage

The following diagram shows a simplified work flow using the system.

![System Diagram](http://cims-bioko.github.io/images/cims-basic-flow.svg)

Describing the flow from left-to-right: 

1. A form capable of collecting information about a campaign or intervention is designed and uploaded to the CIMS server.
2. The form is downloaded by fieldworkers using the CIMS tablet software. They use it to collect information in the field where they may not have Internet access.
3. Once they have Internet connectivity, fieldworkers upload the collected forms to the server.
4. Lastly, uploaded data is downloaded from the server in order to track progress or build custom reports for decision support.

## ODK Concepts

The CIMS leverages tools from the open source data collection system Open Data Kit (ODK) to perform its functions. Due to this choice, the system has some significant limitations. To understand and work around these limitations, it is helpful to understand some basic concepts. 

### Forms

In ODK, forms are files that define the structure, behavior, and language of a survey session. It is used by the data collection interface, ODK Collect, as a template to generate *form instances*, which are filled out by the data collector during a survey session.

### Form Instances

A form instance is the basic unit of data collection in ODK. Each instance corresponds to a survey session with a data collector. Each instance is a file containing answers to questions defined in the form definition. They contain no information about the questions asked. Due to this, form instances are only comprehensible when accompanied by the information in the original form definition.

### Limitations

Forms define the structure of a survey. Instances only include answers to survey questions defined in the original form definition. This means that changing a form definition after instances have been collected based on a previous version of a form can change, or make invalid, the interpretation of previously collected instances.

* Forms, once deployed, are assumed to be unchangeable.
* Form instances, once submitted, are assumed to be unchangeable.
* As long as changes to a form will not change the interpretation of existing form instances, they can be deployed as another distinct *version* of the form. An example of such a change is fixing spelling mistakes in question prompt.
* If changes to a form will change interpretation of existing form instances, the form identifier should be changed, essentially making it a distinct form.
* Because form instances are unchangeable, using an instance to directly represent real-world entities over time is not possible in general.

## CIMS Concepts

## Households

## Individuals

## Users

## Fieldworkers

In the CIMS, there are two types of data: demographic and extended data. These two data sets are treated very differently by the system. Demographic data is information about who (individuals) is living where (households) and their relationships; it comprises the basic demographics of the region. It is collected by field workers using specific forms on the tablet, as is the extending data. However, unlike extended data, the demographic forms undergo a post-processing procedure to create records in a structured database that is subsequently synchronized back to tablets to aid subsequent data entry. Extended data forms can, but do not necessarily, undergo post-processing. 

Examples of both types of forms:

* Demographic: location, individual (submissions are processed to create records for subsequent data entry)
* Extended: vaccination (submissions only include identifiers that attach them to demographic entities)

## Data Collection Life Cycle

The typical life cycle of a form depends on whether it a core demographic form or an extended form. The following attempts to outline the process for each.

### Core Demographic Form

Core demographic forms are tightly coupled to the nearly the entire CIMS system. Because of this fact, changing the demographic forms will likely require changes to nearly every module of the system. The typical life cycle of a demographic form is as follows:

1. A form instance is created on the tablet, possibly related to or pre-filled using local demographic data
2. The created instance is submitted to the server, creating a database record
3. The record is picked up by the Mirth service which delivers it to the demographic surveillance component (CIMS Server)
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

![System Diagram](http://cims-bioko.github.io/images/cims-system-diagram.svg) 

### The Server

On the server-side, CIMS Bioko is made up of three pieces of software:

* CIMS Server (a customized version of OpenHDS)
* ODK Aggregate
* Mirth

#### CIMS Server

CIMS Server is responsible for tracking demographic data (individuals, locations, etc.) and responding to requests from the CIMS Tablet application for validating supervisor logins and demographic data synchronization. Its primary responsibility is handling core form data from the tablets, delivered indirectly through Mirth, to maintain a demographic database. This database is ultimately used, using a manual synchronization process to the CIMS Tablet application, to assist during the data entry process.

#### ODK Aggregate

ODK Aggregate is responsible for hosting data entry forms used for data collection on the tablet. All form definitions, core and extended, are uploaded by an administrator during deployment of the CIMS Bioko system. The form definitions are downloaded from Aggregate to the tablet and form instances (completed forms) are uploaded to Aggregate from the tablet. Aggregate creates one or more database tables for each form and uploaded forms instances are inserted as records in the table. Depending on whether the form definition is core or extended, the records are either routed to Mirth or used directly for reporting purposes.

#### Mirth

Mirth is essentially a tool for systems integration. In the CIMS Bioko system, it is employed to deliver core form data uploaded to ODK Aggregate to the demographic system, CIMS Server. It does this by periodically polling the ODK Aggregate database tables corresponding to the core form definitions. Newly uploaded records are identified, marked, transformed into XML and delivered to CIMS Server where they are processed and incorporated into the core demographic database.

### The Tablet

On the tablet, CIMS Bioko is primarily comprised of two applications:

* CIMS Tablet
* ODK Collect

#### CIMS Tablet

The CIMS Tablet application is the primary interface used by CIMS Bioko users. It is used both by supervisors and field workers to and perform administrative tasks and form data entry respectively. The application is essentially a convenient interface for launching forms in ODK Collect, pre-filled with data based on a location hierarchy. It communicates with CIMS Server for supervisor authentication, and for synchronizing core demographic data used for field worker authentication and pre-filling forms.

#### ODK Collect

The ODK Collect application is what handles all form data entry and form download/upload tasks. It is invoked by CIMS Tablet for certain activities, making it appear to be part of a single application. It only communicates with ODK Aggregate and has no awareness of the CIMS Tablet or Server applications.