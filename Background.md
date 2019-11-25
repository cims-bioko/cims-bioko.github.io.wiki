This article is intended as a brief introduction to the system. It is not meant to be a comprehensive usage or development guide. Understanding the concepts here will allow you to understand more focused technical discussions or documentation.

## Purpose

The Campaign Information Management System (CIMS, pronounced "sims") is a collection of tools originally developed to serve Medical Care Development's Bioko Island Malaria Control and Equatorial Guinea Malaria Vaccine projects in Malabo, Equatorial Guinea. It continues to be used there for the combined successor project, the Bioko Island Malaria Elimination Program. The system is employed as a means to collect information about all households and individuals on the island. It is used for multiple simultaneous campaigns across functional units such as entomology, indoor residual spraying, spatial mapping, etc. It provides fieldworkers a functional tool to collect this information accurately and reliably using mobile computing devices with intermittent network connectivity.

## Basic Usage

The following diagram shows a simplified work flow using the system. We will revisit this with a more detailed description once the relevant concepts have been introduced.

![Simplified CIMS Flow Diagram](http://cims-bioko.github.io/images/cims-basic-flow.svg)

Describing the flow from left-to-right: 

1. A campaign manager, or deployer, creates or update a file containing configuration specifying how the system should implement the campaign. They upload it to the CIMS server.
2. Configuration and data is downloaded to mobile devices by one or more fieldworkers. They use it to collect information in the field where they may not have Internet access.
3. Once they have Internet connectivity, fieldworkers upload the collected data to the server where it is processed.
4. Collected data is downloaded from the server by analysts or decisions makers. They then use their preferred tools to build reports for decision support.

This is generally how the CIMS works. However, as mentioned previously, this description is simplified. It is not complete and it is provided here only to give an initial feel for what the system does before going into finer detail. Before that however, we first need to introduce some concepts.

## ODK Concepts

The CIMS leverages software from the open source data collection system Open Data Kit (ODK). This decision was made early in the initial system design, and it is both a strength and a weakness. While the tools are well-known and the user interfaces are simple for many users to comprehend the data collection process, the system has some significant limitations. Understanding these limitations is important to allow you to work with the system and not against it. We will get to that shortly, but first let's introduce the basic ODK concepts. 

### Forms

In ODK, forms are files that define the structure, behavior, and language of a survey or questionaire. It is used by the data collection application, ODK Collect, as a template to generate *form instances*. A form instance is actually what is filled-out by the data collector during a survey session. 

### Form Instances

A form instance is the basic unit of data collection in ODK. Each instance corresponds to a survey session with a data collector. It is a file containing answers to questions defined in the form definition. Form instances contain no information about the questions asked, only the results. As a result, form instances are only fully comprehensible when interpreted in the context of the form definition, the template it was created from. For instance, selection questions may not have human-readable labels like "Captured" or "Not captured" and rather could simply contain values like '1' or '2'.

### Consequences of using ODK

Summarizing, forms define the structure, behavior, and language of a survey. Form instances are the basic unit of datain ODK. They are generated using the form as a template and completed by a data collector. Form instances contain just data values and can not be fully interpreted without the form. The tight relationship between forms and form instances has consequences. Since understanding the data in an instance is dependendent on the form, changing a form after instances have been created from it can change the meaning and interpretation of data already collected. For this reason, there are some rules to follow to avoid such problems:

* Forms, once deployed, are unchangeable with minor exceptions.
* Form instances, once submitted, are unchangeable.
* As long as changes to a form will not change the interpretation of existing form instances, the updated form can be deployed as another version of the same form. For example, fixing spelling mistakes in question prompt.
* If changes to a form will change interpretation of existing form instances, the form identifier must be changed and deployed as a new form.

Due to form instances being effectively unchangeable using them to directly represent real-world objects that change over time is generally not possible with a reasonable amount of effort. Since the purpose of the CIMS is to capture data on real-world objects or entities, like location and individual, using this system as its primary data collection interface presents an obvious challenge.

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

The CIMS uses these capabilities to control how forms are generated and inspect them after they are complete. Using information contained in completed forms, the system can create entity records locally on the mobile device. In newly generated forms, it can embed unique identifiers to known entities so forms include an explicit reference to related entites, for example a visit form can include ids of the household and/or individuals visited. This is how the CIMS supports offline data collection using ODK forms on the mobile device. The mobile forms and entities are temporary though. When forms are submitted to the server, a similar process is performed to update the server's database. The server database, which then contains information from all the various mobile devices submitting forms, provides synchronization facilities for mobile devices to update their databases to ensure they work with current data.

## The Life Of a Form (Instance)

The typical life cycle of a form instance depends on whether it is used to populate and maintain entities or one that merely relates to existing entities. The following outlines the typical process for each.

### Core Forms

Previously, forms used to maintain entities like individuals and locations were called 'demographic' or *core* forms. These forms were special in that the system depended directly on them being present. The system also depended on their internal structure. This was because the server software had built-in rules to handle these forms in order to maintain these core entities. Because of this fact, changing the core forms often required changes to nearly every piece of the system (such as the server and mobile app). However, upcoming changes allow these rules to be specified as campaign configuration. This means that a campaign may use whatever forms they wish to populate individuals or locations. The life cycle of such a form is as follows:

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

As mentioned above, historically forms that were not *core* forms and do not maintain entity records like individuals and locations were called extended forms. The CIMS software is unaware of the specifics of extended forms so changing them does not require changes to every part of the system. As mentioned previously, when campaigns can configure their own rules, the core/extended categories blur a bit, since the system will know very little about all forms and processing details will be part of campaign configuration. However, these categories likely will still be present. Some forms will populate and manage entity data and the forms themselves will not be as useful as the entities they manipulate. Other forms will only reference those entities to capture their relationship, such as a visit form including a location or individual id. In this case, the forms submissions themselves are the primary data source, there are no entities the supercede their purpose. These types of forms can often simpler to deploy and are easier to access with tools like Briefcase (as long as you don't need to merge entity data with them as well). The typical life cycle of an extended form is:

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

CIMS Bioko is comprised of multiple software applications integrated to appear as one. The components and their responsibilities are described here.

![System Diagram](http://cims-bioko.github.io/images/cims-system-diagram.svg) 

### On The Server

CIMS Server is responsible for tracking demographic data (individuals, locations, etc.) and responding to requests from the CIMS Tablet application for validating supervisor logins and demographic data synchronization. Its primary responsibility is handling core form data from the tablets, delivered indirectly through Mirth, to maintain a demographic database. This database is ultimately used, using a manual synchronization process to the CIMS Tablet application, to assist during the data entry process.

### On Mobile

On the tablet, the CIMS is mainly comprised of two applications: CIMS Mobile and CIMS Forms.

#### CIMS Mobile

The CIMS Mobile application is the primary interface used by CIMS Bioko fieldworkers for data entry. The application augments the form-based functionality of the Forms app with support for creating and maintaining entities like location and individual, along with other features. It pre-fills forms with based on where you launch them in a hierarchy. It also communicates with CIMS Server for authenticating the device and for synchronizing data used for offline fieldworker authentication and for entity data captured by other devices.

#### CIMS Forms

The ODK Forms application is what handles all form data entry and form download/upload tasks. It is invoked by CIMS Mobile for certain activities, making it appear to be part of a single application. It communicates separately to CIMS Server using ODK protocols and does not directly interact with the CIMS Mobile application.

### Other Components

There are a few other services and applications that can be used as part of the CIMS, Briefcase and Sidecar.

#### Briefcase

Currently, the system supports the full ODK Briefcase protocol, which means you can use the official ODK Briefcase application with CIMS Server. However, due to instability of the APIs it is likely that a CIMS version of Briefcase may be provided in the future. Typically, Briefcase is used to pull raw form submissions from the server. Once exported the user can export them into tabular CSV data format for importing and analyzing in other tools. This facility can be particularly useful when you are not interested in real-time updates to the data collected and you do not need information about entities like location and individual.

#### Sidecar

This service is one that few users will be aware of when in use, but can be critical in certain deployments - especially when bandwidth is limited and the number of mobile devices syncing on that connection is high. Sidecar is software that can be deployed on an inexpensive computer, such as a Raspberry Pi, that provides fast synchronization services on the local network. Sidecar allows all devices on the local network to sync to it rather than the remote server. This reduces Internet bandwidth usage considerably when there are a large number of devices, since only one copy of a remote database needs to be fetched. For example, without sidecar, if 25 devices in the same office attempt to synchronize a database of 100MB, collectively they will consume 25*100MB of data, or roughly 2.5GB. With sidecar, only the sidecar device syncs the database down. The mobile devices sync to the sidecar, so only a single download of 100MB is performed. In addition to efficient use of data sidecar also can make syncing feel much faster for users because local area network speeds are considerably faster than remote speeds. While the sidecar won't make your Internet connection faster, it will use it better and mobile users will swear it is as fast as lightning.