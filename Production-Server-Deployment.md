The following article outlines the production deployment setup for the cims-bioko.org site running on Amazon Web Services.

## Overview

The production site is composed of a number of different components. Currently, they are:

* CIMS Server (BIMEP)
* CIMS Server (Impact Malaria)
* CIMS Convert
* CIMS Validate
* HTTPS Redirector

These services are deployed using docker containers on an Amazon ECS cluster. This allows for easy reprovisioning since configuration does not depend on the host environment.