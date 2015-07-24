# Deployment

The following article describes how to deploy the components of CIMS Bioko on an Ubuntu 14.04 Linux system. For a high-level description of how the components fit together, please see [[Background]].

## Basic Server Setup

Before we start, we need to install dependencies required to run the system applications and respective deployment scripts. 

### Installing Java 7

The major server applications, openhds-server, ODK Aggregate and Mirth, all require Java to run. We start the installation be first installing Oracle Java 7. Unfortunately, the licensing doesn't allow installing from open repositories directly. We have to use a third-party repository that scripts Oracle's installer, working around the licensing restrictions.

    # Add the third-party apt repository for the installer
    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:webupd8team/java
    
    # Update the apt indexes, including the new repository
    sudo apt-get update
    
    # Install the java 7 package
    sudo apt-get install oracle-java7-installer


### Installing MySQL Server

In addition to the Java VM, all of the server applications store their data in the MySQL relational database (with some configuration, later). First we need to install the MySQL database server so we can configure it for the applications.

    # Install MySQL using a standard package
    sudo apt-get install mysql-server

### Customizing MySQL Server Configuration (Optional)

For the production configuration, we make some changes to the default server configuration. They are not strictly necessary to run the system, but may be useful for a production deployment. 

#### Remote Connections

By default, the MySQL service only binds to the local interface. This means that connections from the server itself, over the loopback device, can connect to the server. These instructions assume you are installing all server applications on the same system, which will work just fine this way. The following change is only required if you wish to allow direct connections from remote clients to the database. The production setup does this so developers and data managers can run queries against the production data.

First change the following setting to match in /etc/mysql/my.cnf:

    bind-address = 0.0.0.0

Afterwards, you must restart MySQL:

    # Restart the MySQL service so our change can take effect
    sudo service mysql restart

#### Data File Per Table

As described in [[Background]], the system uses the Mirth service to synchronize data between the separate server applications, making them appear to be one system. Historically, production stability issues have occurred where a poorly-configured Mirth service eventually fills the entire disk. By default MySQL stores all tables in a single data file, sharing freed space among multiple tables. After such an event, deleting records or truncating a table does not shrink the data file, making system recovery more difficult. Prior to addressing the mirth configuration, the following configuration allowed us to recover the system by allowing us to shrink the runaway table's data file and recovering the used storage.

Edit the /etc/mysql/my.cnf, enabling innodb_file_per_table under the [mysqld] section:

    [mysqld]
    ...
    innodb_file_per_table=1

Once you have changed the server configuration file, restart the service:

    # Restart MySQL server to enable file-per-table
    sudo service mysql restart

### Creating MySQL Users

The following creates database users for the system applications: OpenHDS, ODK Aggregate and Mirth.

#### Connecting to MySQL

The remaining sections assume you know how to connect to MySQL and run commands as the root user. There are graphical tools like MySQL Workbench, but without installing additional packages you can just use the mysql client:

    # Connect to the local MySQL database as root, prompting for password
    mysql -u root -p

#### Initial User and Database Creation

Before we can setup and run the server applications, users with appropriate privileges need to exist. The following script creates enough to setup the system. The passwords have been replaced with ???, please supply your own.

    # OpenHDS sets up its own database, just create a user with enough privileges
    grant all on openhds.* to 'openhds'@'localhost' identified by '???';
    
    # Same with ODK Aggregate
    grant all on odk_prod.* to 'odk'@'localhost' identified by '???';
    
    # A dedicated user for our Mirth Channel, with limited access to ODK database
    grant select,update on odk_prod.* to ‘mirth_odk’@’localhost’ identified by ‘???’;
    
    # Mirth does not setup its own database - create it
    CREATE DATABASE IF NOT EXISTS mirthdb; 
    
    # Create a user for the Mirth service
    grant all on mirthdb.* to 'mirthdb'@'localhost' identified by '???';
    
    # The following are optional, they allow remote access to the different databases.
    grant all on openhds.* to 'openhds'@'%' identified by '???';
    grant all on odk_prod.* to 'odk'@'%' identified by '???';
    grant all on mirthdb.* to 'mirthdb'@'%' identified by '???';
    
    # Ensure the changes take effect and exit the MySQL client
    flush privileges;
    exit;

### Installing Apache Tomcat

#### Downloading Tomcat

    cd ~/OpenHDS
    wget http://mirrors.ibiblio.org/apache/tomcat/tomcat-8/v8.0.14/bin/apache-tomcat-8.0.14.tar.gz
    tar -zxf apache-tomcat-8.0.14.tar.gz
    ln -s apache-tomcat-8.0.14 openhds-tomcat

#### Install the JDBC for Tomcat

    cd ~/OpenHDS
    wget http://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-5.1.31.tar.gz
    tar -zxf mysql-connector-java-5.1.31.tar.gz
    cp mysql-connector-java-5.1.31/mysql-connector-java-5.1.31-bin.jar openhds-tomcat/lib

### Configuring Apache Tomcat

#### Tomcat Remote Debugging and Bigger Heap

    touch ~/OpenHDS/openhds-tomcat/bin/setenv.sh
    echo "export JPDA_ADDRESS=8000" >> ~/OpenHDS/openhds-tomcat/bin/setenv.sh
    echo "export JPDA_TRANSPORT=dt_socket" >> ~/OpenHDS/openhds-tomcat/bin/setenv.sh
    echo "export JAVA_OPTS=\"-Xms256m -Xmx1024m -XX:PermSize=64m -XX:MaxPermSize=1024m\""  >> ~/OpenHDS/openhds-tomcat/bin/setenv.sh

#### Increasing Tomcat connectionTimeout to Accommodate Limited Connectivity

Edit ~/OpenHDS/openhds-tomcat/conf/server.xml and change the connectionTimeout value:

    connectionTimeout="60000"

#### Allow ODK Aggregate to Access Session Cookies

Edit ~/OpenHDS/openhds-tomcat/conf/context.xml so the Context entry looks like:

    <Context useHttpOnly="false">


### Installing Development Tools

    # Install Git
    sudo apt-get install git
    
    # Install Maven
    sudo apt-get install maven

### Installing CIMS Bioko Applications

    cd ~/OpenHDS
    git clone https://github.com/cims-bioko/openhds-server.git
    git clone https://github.com/cims-bioko/mirth-channels.git
    git clone https://github.com/cims-bioko/mobile-forms.git
    git clone https://bitbucket.org/usmrgcopenhds/openhds-deployment-helpers.git

Modify Deployment Helpers with Local Configuration

cd ~/OpenHDS
edit openhds-deployment-helpers/openhds-env.sh
change paths, credentials to match local machine

ODK Aggregate
To install ODK Aggregate via ssh, you may wish to use "ssh -Y", which will enable you to follow the graphical setup wizard remotely.

Download the Installer (take the latest version)
wget --max-redirect=3 http://opendatakit.org/download/4456/ -O ODKAggregateInstaller.run
chmod +x ODKAggregateInstaller.run

Run the Installer and Follow the Wizard
./ODKAggregateInstaller.run

install in ~/OpenHDS/ODKAggregate
use MySQL
don't set up SSL certificate (for now?)
use port 8080
use IP your host name, like bioko-cims-test.rcg.usm.maine.edu
use database credentials odk:odk
use database name odk_prod
use instance name like "Bioko CIMS test server at USM RCG"
give an admin username to log in with like openhds

Deploy the ODK Aggregate Web App
cp -f ~/"OpenHDS/ODKAggregate/ODK Aggregate/ODKAggregate.war" ~/OpenHDS/openhds-tomcat/webapps/

BNA: We’re not using the ODK-generated script? Why?
Initialize the ODK Database (it doesn't do it automatically)
mysql -uodk -podk -e "DROP DATABASE IF EXISTS odk_prod"
mysql -uodk -podk -e "CREATE DATABASE odk_prod"

Restart Tomcat (if needed)
cd ~/OpenHDS/openhds-deployment-helpers
./restart-openhds-tomcat.sh

Upload Forms to ODK Aggregate
Visit ODK Aggregate in your browser at a Url like bioko-cims-test.rcg.usm.maine.edu:8080/ODKAggregate

Note: the first time you log in to ODKAggregate from your browser, you need to use the admin username you supplied to the  wizard.  The default password is "aggregate".  You should change this password immediately.

BNA: The following failed with “HTTP Status 400 - Form did not specify a Form ID. For information on Form ID please check the Open Data Kit FAQ”. To work correctly, the forms need to have values interpolated. Run mvn package and get them from target/classes instead.
Click on the Form Management tab
Click Add New Form
Choose a form definition like ~/OpenHDS/mobile-forms/src/main/resources/individual.xml
Click Upload Form

Note: if you are using your local browser, and not the browser on the server, you will need to clone the mobile-forms repository on your local machine.  See above.

Mirth
Download the Mirth Installer (take the latest version)
BNA: Yuck, it requires root to install. Good thing I was working in a VM.
cd ~/OpenHDS
wget http://downloads.mirthcorp.com/connect/3.1.0.7420.b1421/mirthconnect-3.1.0.7420.b1421-unix.sh
chmod +x mirthconnect-3.1.0.7420.b1421-unix.sh

Run the Mirth Installer in Console Mode
sudo ./mirthconnect-3.1.0.7420.b1421-unix.sh -c

install to /home/openhds/OpenHDS/Mirth
use web start port 8081
use Administrator port 8443
BNA: Why use non-default locations here?
put application data at /home/openhds/OpenHDS/MirthAppData
put logs at /home/openhds/OpenHDS/MirthAppLogs
do install service
don't start manager

Tell Mirth to use MySql Instead of Derby
BNA: What is the advantage of using mysql here? Control issues perhaps?
sudo service mcservice stop

sudo nano ~/OpenHDS/Mirth/conf/mirth.properties
database = myslq
database.url = jdbc:mysql://localhost:3306/mirthdb
database.username = mirthdb
database.password = mirthdb

sudo service mcservice start

Set up the Mirth Connect Administrator via Java Web Start
Visit Mirth in your browser at a Url like bioko-cims-test.rcg.usm.maine.edu:8081
click "Launch Mirth Connect Administrator" to download and run the Mirth Administrator

You might need to launch the application from the command line.  You should use the Oracle version of Java Web Start because Mirth is incompatible with other versions.
cd ~/Downloads
/usr/lib/jvm/java-7-oracle/bin/javaws webstart.jnlp

log in with default credentials, admin:admin

Note: Mirth might hang up saying "Please wait: Loading components".  If you close the window and relaunch webstart.jnlp, it might go faster.

create a new user, openhds:openhds
Configure Mirth Channels for OpenHDS
Note: if you are working from your local machine, and not on the server, you will need to clone the mirth-channels repository on your local machine.  See above.

Log in to Mirth Connect Administrator

On the left, click Channels -> Edit Global Scripts -> Import Scripts
choose ~/OpenHDS/mirth-channels/src/main/resources/global-scripts.xml
On the left, click Save Scripts
BNA: I edited the script after saving to reflect alternative passwords I configured.

On the left, click Channels -> Edit Code Templates -> Import Code Templates -> 
choose ~/OpenHDS/mirth-channels/src/main/resources/code-templates.xml
On the left, click Save Templates

On the left, click Channels -> Import Channel
choose ~/OpenHDS/mirth-channels/src/main/resources/Census Events.xml
On the left, click Save Changes

On the left, click Channels -> Redeploy All
On the left, click Dashboard -> Redeploy All

Tell Mirth to Periodically Prune Metadata
This prevents the mirth database from bloating and eating up the whole disk, which really happened once (47GB!).

Log in to Mirth Connect Administrator

On the left, click Settings
Choose the Data Pruner tab
Under Schedule, clock Daily
Under Prune Settings choose:
block size = 0
prune events = yes
prine event age = 31 days

On the left, click Save

Import Baseline Data from a Spreadsheet to OpenHDS Database
cd ~/OpenHDS/openhds-deployment-helpers
./stop-openhds-tomcat.sh
./database/sample-data/run-me.sh
BNA: This failed while importing sample data due to not having a sample user. I removed the drop statement from the script and reran it successfully. The last step in the script, the data migration seems to take a long time due to a joined update. It would be nice to rewrite this so it’s more clear.
Build the OpenHDS Server and Deploy to Tomcat
cd ~/OpenHDS/openhds-deployment-helpers
./update-and-redeploy-openhds.sh
./restart-openhds-tomcat.sh

BNA: This pattern of deployment could be improved considerably. Copying configs into a source tree, rebuilding for deployment and force removal of data from a running tomcat instance’s webapp directory should all be unnecessary. Worse, they require the entire build system just to deploy what should be a (tested) pre-built binary.

Now you should be able to visit the server at an address like
http://localhost:8080/openhds

OpenHDS Tablet
You should now be able to use the server with an OpenHDS tablet, including syncing data and uploading forms.

BNA: I figured out how to get this working: 1. supervisor -> openhds user 2.) use adb reverse to expose openhds on a device-local port 3.) configure openhds-tablet to point at http://localhost:port/openhds 4.) login as supervisor (needed to fetch data from server) 5.) Fix NPE defect in ChecklistFragment#setupApproveAdapter when no form instances are found 6.) Retry #4 7.) Manually sync the data

BNA: Need to install ODK Collect along-side openhds-tablet, but trying to start a form will not be usable without more setup. You can do this multiple ways, download them from Aggregate or 

Upload the forms from the mobile-forms project into your installation of Aggregate.
On the mobile device, configure ODK Collect’s URL to Aggregate in General Settings>Configure platform settings.
Within ODK Collect, ‘Get Blank Form’ for forms referencable from openhds-tablet
