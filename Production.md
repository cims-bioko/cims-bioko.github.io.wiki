This article outlines information about the production installation of CIMS Bioko, both for stakeholders and developers interested in understanding the production system.

## Hosting

The production system is currently hosted using Amazon Web Services, within the EU-WEST region since it is physically located closer to the operation in Bioko. There are currently two EC2 instances being maintained:

* Mirror - Used as a utility host for staging data and production changes, IP changes
* Production - Accessible at http://cims-bioko.org:8080, used by the field team in Bioko, Elastic (unchanging) IP

## Configuration

Currently, the configuration is quite simple. Each instance houses a complete CIMS Bioko configuration within a single installation of Ubuntu Linux. The hosts use EBS volumes for persistent storage, and currently splits the storage across three volumes:

* Root - Typical Linux root filesystem, including software required for a usable Linux system.
* Temp - A volume for the Linux /temp directory. Used so MySQL sorting/aggregation doesn't fill the root file system and threaten system availability.
* Data - The volume where all of the mission critical data from MySQL is stored.

## Backups

Backups are periodically taken in the form of EBS snapshots. They are created and managed by a script running via cron on the production instance. Once created, snapshots can be transformed into EBS volumes which can then be attached to instances for recovery and restoration.

## Access

Access to the production environment is currently managed through the AWS Management console. For access to the environment, developers should send a request through the [[developer's group|Communicating]].