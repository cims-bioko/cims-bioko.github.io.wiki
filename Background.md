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

These are typically created and managed using the CIMS web application, and are affected by ODK form submissions. In addition to these, the system also manages data for ODK forms and form instances (called "form submissions" in the CIMS).

## Bridging The Gap

To track entities using ODK forms, the CIMS takes advantage of the following capabilities of the ODK-based mobile app:

1. You can register and delete forms from outside the ODK app
2. You can edit a form from another app and get the result on success
3. You can send forms from outside the ODK app
4. You can design ODK forms that can launch activities in another app from ODK 

The CIMS uses these capabilities to control how forms are generated and inspect them after they are complete. Using information contained in completed forms, the system can create entity records locally on the mobile device. In newly generated forms, it can then embed unique identifiers to those entities so the forms reference the entity they are related to. This is how the CIMS supports offline data collection using ODK forms on the mobile device. These forms and entities are temporary though. When forms are sent (submitted) to the server, a similar process is performed to update the server's database. The server database, which contains information from all the various mobile devices submitting forms, is synchronized down to the various mobile devices periodically to ensure they work with recent data.

## The Life Of a Form (Instance)

The typical life cycle of a form instance depends on whether it is used to populate and maintain entities or one that merely relates to existing entities. The following outlines the typical process for each.

### Core Forms

Previously, forms used to maintain entities like individuals and locations were called 'demographic' or *core* forms. These forms were special in that the system depended directly on them being present. The system also depended on their internal structure. The reason is the server software had built-in rules to handle these forms in order to maintain these core entities. Because of this fact, changing the core forms often required changes to nearly every piece of the system (such as the server and mobile app). However, upcoming changes allow all of these rules to be specified as campaign configuration. This means that a campaign may use whatever forms they wish to populate individuals or locations. The life cycle of such a form is as follows:

1. A fieldworker navigates down the hierarchy to an entity of interest and taps a launcher button
2. A form instance is created by the CIMS mobile app, pre-filled using entity data
3. The form instance is registered with the ODK mobile forms client
4. The form is launched in the ODK mobile forms client to be edited by a fieldworker
5. The form is completed by the fieldworker in the ODK mobile forms client
6. The CIMS mobile app is notified of the completed form and consumes it, creating local entity data, etc.

At this point, the fieldworker can continue creating additional forms, which can reference created local entities by starting back at 1. The forms and entity records created at this stage are provisional and local to the tablet. To make them permanent, the fieldworker submits forms to the server like the following:

7. The fieldworker submits the form to the server
8. The server detects unprocessed submissions and processes them in order using campaign-specific rules, creating entities, etc.
10. Peridically, a mobile database export is run for the campaign for synchronizing data to the mobile devices
11. Periodically, the mobile devices synchronize their data with the export generated on the server
12. Once the data is synchronized, entities collected on onther devices will be available and the fieldworker can repeat the cycle by starting back at step 1

### Extended Forms

As mentioned above, historically forms that were not *core* forms and do not maintain entity records like individuals and locations were called extended forms. The CIMS software is unaware of the specifics of extended forms so changing them does not require changes to every part of the system. With upcoming changes, the distinct between these two categories becomes less important since the system will no longer depend on the internals of core forms. In any case, the typical life cycle of an extended form is:

1. A fieldworker navigates down the hierarchy to an entity of interest and taps a launcher button
2. A form instance is created by the CIMS mobile app, pre-filled using entity data
3. The form instance is registered with the ODK mobile forms client
4. The form is launched in the ODK mobile forms client to be edited by a fieldworker
5. The form is completed by the fieldworker in the ODK mobile forms client
6. The CIMS mobile app is notified of the completed form *and does nothing*

To make the provisional forms permanent:

7. The fieldworker submits the form to the server

Here you can see extended forms are handled in a simpler way. Local entities are not created or modified on the tablet and the form submission is only stored when submitted to the server. No entities are created and collected data is not synchronized back to the mobile devices.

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