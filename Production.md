This article outlines information about the production installation of CIMS Bioko, both for stakeholders and developers interested in understanding the production system.

## Hosting

The production system is currently hosted using Amazon Web Services, within the EU-WEST region since it is physically located closer to the operation in Bioko. There is currently one EC2 instance being maintained:

* Production - Accessible at https://cims-bioko.org, used by the field team in Bioko, Elastic (unchanging) IP

## Configuration

Currently, the configuration is quite simple. Each instance houses a complete CIMS Bioko configuration within a single installation of Ubuntu Linux. The hosts use EBS volumes for persistent storage, and currently splits the storage across three volumes:

* Root - Typical Linux root filesystem, including software required for a usable Linux system.
* Temp - A volume for the Linux /temp directory. Used so MySQL sorting/aggregation doesn't fill the root file system and threaten system availability.
* Data - The volume where all of the mission critical data from MySQL is stored.

## Backups

Backups are periodically taken in the form of EBS snapshots. They are created and managed by a script running via cron on the production instance. Once created, snapshots can be transformed into EBS volumes which can then be attached to instances for recovery and restoration.

## Access

Access to the production environment is currently managed through the AWS Management console. For access to the environment, developers should send a request through the [[developer's group|Communicating]].

## Renewing/Updating SSL/TLS Certificate

Once a year, the x509 certificate the production server is using for TLS/SSL expires. When this occurs, clients will no longer be able to easily connect to the server. Before the expiration date, the x509 certificate should be renewed and updated to prevent services from being interrupted. The following describes the process used as of January 17, 2017 to renew after an unexpected expired cert.

### Renewing the Certificate at GoDaddy

To start with, we need to have GoDaddy issue another signed certificate for cims-bioko.org. To do that, we perform the following (the site may change slightly by the time you need to do it again):

* Login to godaddy.com using the account EGMCDI (Megan Perry created account)
* Navigate to SSL certificates
* You should see a cert for 'cims-bioko.org', click 'Options'
* Renew the certificate for the desired duration (has been 1 year at-a-time so far)
* Download renewed certs for 'cims-bioko.org', click 'Manage', then 'Download'
* You will download a zip file with one or more certificate files, this is what you will need to use to update the server

### Updating the Certificate in Tomcat

Once we have downloaded the zip file containing the certificates, we should just be able to update the existing tomcat.keystore file with the numbered .crt file. The zip I downloaded contained three files:

1. gd_bundle-g2-g1.crt - Go Daddy Certificate Bundles - G2 With Cross to G1, includes Root
2. gdig2.crt - Go Daddy Secure Server Certificate (Intermediate Certificate) - G2
3. &lt;hex digits&gt;.crt - the new signed cert for the renewed host (in our case, cims-bioko.org)

When I renewed, I didn't update anything but the host certificate. To do that, I uploaded the cert to the production server and did the following:

```bash
# Shutdown Mirth service
sudo service mcservice stop
# Shutdown CIMS service
sudo service cims stop
# Change ownership of certificate file to openhds user
sudo chown openhds cims-bioko.org.zip
# Moved certificate file to openhds home directory
sudo mv cims-bioko.org.zip ~openhds
# Change to openhds user
sudo su - openhds
# Back-up the existing keystore
cp tomcat.keystore tomcat.keystore-orig
# Import the new cert in the keystore
keytool -keystore tomcat.keystore -trustcacerts -importcert -file ssl-certs/<hex-digits>.crt -alias tomcat
# Change back to normal user
exit
# Restart CIMS service
sudo service cims start
# Restart Mirth
sudo service mcservice start
```
