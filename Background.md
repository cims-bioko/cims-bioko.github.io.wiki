This article is intended as a brief introduction to the system. It is not meant to be a comprehensive usage or development guide. Understanding the concepts here will allow you to understand more focused technical discussions or documentation.

## Purpose

The Campaign Information Management System (CIMS, pronounced "sims") is a collection of tools originally developed to serve Medical Care Development's Bioko Island Malaria Control and Equatorial Guinea Malaria Vaccine projects in Malabo, Equatorial Guinea. It continues to be used there for the combined successor project, the Bioko Island Malaria Elimination Program. The system is employed as a means to collect information about all households and individuals on the island. It is used for multiple simultaneous campaigns across functional units such as entomology, indoor residual spraying, spatial mapping, etc. It provides fieldworkers a functional tool to collect this information accurately and realiably using mobile computing devices without constant network connectivity.

## Basic Usage

The following diagram shows a simplified work flow using the system.

![System Diagram](http://cims-bioko.github.io/images/cims-basic-flow.svg)

Describing the flow from left-to-right: 

1. A form capable of collecting information about a campaign or intervention is designed and uploaded to the CIMS server.
2. The form is downloaded by fieldworkers using the CIMS tablet software. They use it to collect information in the field where they may not have Internet access.
3. Once they have Internet connectivity, fieldworkers upload the collected forms to the server.
4. Lastly, uploaded data is downloaded from the server in order to track progress or build custom reports for decision support.

## ODK Concepts

The CIMS leverages software and concepts from the open source data collection system Open Data Kit (ODK). This choice is both a strength and a weakness. While the tools are well-known and the user interfaces simple enough for many users to comprehend the data collection process, the system has some significant limitations. Understanding these limitations is important to allow you to work with the system and not against it. First, let's introduce some basic ODK concepts. 

### Forms

In ODK, forms are files that define the structure, behavior, and language(s) of a survey or questionaire. It is used by the Android-based data collection application, ODK Collect, as a template to generate *form instances*. Form instances are actually what is filled-out by the data collector during a survey session.

### Form Instances

A form instance is the basic unit of data collection in ODK. Each instance corresponds to a survey session with a data collector. It is a file containing answers to questions defined in the form definition. Form instances contain no information about the questions asked and, as a result, form instances are only comprehensible when interpreted in the context of the original form definition. For instance, multiple select questions will not use thier human-readable labels like "Captured" or "Not captpured" and rather could contain values like '1' or '2' meaning the same thing.

### Consequences of using ODK

Forms define the structure of a survey. Instances are survey data generated using that template and filled-out by a data collector and can only be fully interpreted along with the form. While not obvious, that instance data is dependendent on the form means that changing a form after instances have been created from it can and will change the meaning and interpretation of data already collected. For these reasons, and some more technical ones, using ODK for long-term data storage comes with the following rules or conventions:

* Forms, once deployed, are unchangeable with a few limited exceptions.
* Form instances, once submitted, are unchangeable.
* As long as changes to a form will not change the interpretation of existing form instances, the updated form can be deployed as another version of the same form. Fixing spelling mistakes in question prompt, for example.
* If changes to a form will change interpretation of existing form instances, the form identifier should be changed and the form deployed separately, essentially making it a separate form altogether.

So, due to form instances being effectively unchangeable, using them to directly represent real-world entities that change over time is generally not possible without an reasonable amount of effort. Since a major purpose of the CIMS is to capture data on real-world entities like location and individual, using ODK as its primary data collection interface presents an obvious challenge.

## CIMS Concepts

To be able to easily track real-world entities like individuals and locations over time, ODK is not enough. While its ease of use and features for form development are great for taking surveys, it really does not work very well for longitudinal tracking (tracking over time). The primary function of the CIMS is to add facilities around ODK to enable tracking entities, such as individuals and locations, over time. By enabling inventory of all the people and buildings of Bioko Island, Equatorial Guinea it allows subsequent interventions to directly relate their activities to known locations and households. The following are some important concepts the CIMS introduces outside of ODK.

### Database Entities

In contrast to ODK's forms, the CIMS maintains a database of real-world entities. The most important are:

* Hierarchy: an organizational hierarchy, under which households are located
* Households: geo-locatable locations where individuals reside
* Individuals: people traceable back to a household

The above entities are typically created and updated using ODK and are effectively the user's data. The following entities are also represented in the system. They define the details necessary for the operation of the data collection system.

* Users: people that will interact with the CIMS server without using the mobile client
* Devices: a mobile data colection device possibly shared by one or more fieldworkers to collect data
* Fieldworkers: people with the ability to collect data on a mobile device
* Campaign: A uniquely-named intervention. It encapsulates all the users, devices, fieldworkers, forms, and behavior required to deploy a campaign using the system.

These are typically created and managed using the CIMS server web application, and are not usually affected by ODK form submissions. In addition to these, the system also manages data for ODK forms and form instances (though they are called "form submissions" in the CIMS).

### Demographic and Extended Forms

In the CIMS, there are two types of ODK forms: demographic and extended. Demographic forms capture information about who (individuals) is living where (households) and some simple relationships; they are used to capture a snapshot of the basic demographic makeup of the region. They are collected by fieldworkers using dedicated forms on the tablet, much like extended forms. However, unlike extended forms, demographic forms include key pieces of information necessary for creating and/or maintaining CIMS entities. Upon submission, they undergo critical post-processing procedures that translate forms into database operations to maintain a structured database. This database is subsequently synchronized back to tablets to support subsequent data entry based on the entire population of entities. Extended forms are more loosely connected to the system. They can, but do not necessarily, have associated post-processing procedures. Generally speaking, they do not assume the responsibility of managing the tracked entities. Instead, these forms are anchored to, or are injected with, information from a tracked entity rather than creating or manipulating them.

Examples of both types of forms:

* Demographic: location, individual, hierarchy (submissions are processed to create records for subsequent data entry)
* Extended: vaccination visit (submissions only include identifiers from a demographic entity, in this case, individuals)

## Form Life Cycle

The typical life cycle of a form depends on whether it a demographic form or an extended form. The following attempts to outline a typical process for each.

### Demographic Forms

Demographic forms are tightly coupled to the CIMS system. Because of this fact, changing the demographic forms often require changes to nearly every piece of the system (server, mobile app). The typical life cycle of a demographic form instance is as follows:

1. A form instance is created on the tablet, possibly pre-filled using tablet-local entity data
2. The created instance is submitted to the server, creating a database record
3. The record is identified and processed by the form processing service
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