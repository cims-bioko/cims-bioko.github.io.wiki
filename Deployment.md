The following article describes how to deploy the components of CIMS Bioko on an Ubuntu 14.04 Linux system. For a high-level description of how the components fit together, please see [[Background]].

## Server Setup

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

As described in [[Background]], the system uses the Mirth service to synchronize data between the separate server applications, making them appear to be one system. Historically, production stability issues have occurred where a poorly-configured Mirth service eventually fills the entire disk. By default MySQL stores all tables in a single data file, sharing freed space among multiple tables. After such an event, deleting records or truncating a table does not shrink the data file, making system recovery more difficult. Prior to addressing the mirth configuration, the following configuration allowed us to recover the system by allowing us to shrink the runaway table's data file and recovering the used storage. When running mirth with a proper configuration, it is entirely optional.

To configure it, edit the /etc/mysql/my.cnf enabling innodb_file_per_table under the [mysqld] section:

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

    # If running MySQL 5.7.4-5.7.10 you may want to disable auto password expiration
    alter user 'openhds'@'%' password expire never;
    alter user 'odk'@'%' password expire never;
    alter user 'mirthdb'@'%' password expire never;
    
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

#### Accommodating Clients with Slow Connections

Edit ~/OpenHDS/openhds-tomcat/conf/server.xml and change the Connector configuration to include the following:

    <Connector ...
               
               <!-- Wait longer before timing out, connections may be slower than usual -->
               connectionTimeout="60000"
               ...
               <!-- Enable GZIP compression for xml, speeds up sync on slow connections -->
               compression="on"
               compressionMinSize="2048"
               compressableMimeType="application/xml"
               useSendfile="false" ... />

#### Mirth HTTP 1.1 Keep-alive Workaround

If you run a version of Mirth Connect that is affected by [MIRTH-3962](http://www.mirthcorp.com/community/issues/browse/MIRTH-3962) and can not upgrade, you can work around the issue by enabling a separate HTTP connector that disables HTTP keep-alive and reconfigure the Mirth channel to use that instead. 

Edit ~/OpenHDS/openhds-tomcat/conf/server.xml and change the Connector configuration to include the following:

    <!-- a separate thread pool only for mirth-related http requests -->
    <Executor name="utility" namePrefix="util-http-" maxThreads="5" minSpareThreads="2"/>
    
    <!-- a separate connector configured to work around MIRTH-3962 -->
    <Connector executor="utility" port="8888" protocol="HTTP/1.1" maxKeepAliveRequests="1" />

Once this is configured, you can update the mirth channel destinations to point to port 8888.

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

#### Configure Deployment Scripts

The openhds-deployment-helpers repository contains scripts for completing the installation of the CIMS Bioko system applications. Depending on how you setup your environment, you may have to configure the scripts for them to work correctly for your system.

Open the openhds-deployment-helpers/openhds-env.sh script and check the various settings match your environment. If not, correct them to match your desired setup.

#### Installing ODK Aggregate

To install ODK Aggregate over ssh, you may wish to use X forwarding using "ssh -Y", which will enable you to follow the graphical setup wizard remotely. However, for this to work you need to run a local X server. This is usually the default on Linux/Unix desktop systems, but you will likely have to setup such an environment on other operating systems.

    # Download the Installer (take the latest version)
    wget --max-redirect=3 http://opendatakit.org/download/4456/ -O ODKAggregateInstaller.run
    chmod +x ODKAggregateInstaller.run
    
    # Run the Installer and Follow the Wizard
    ./ODKAggregateInstaller.run

* install in ~/OpenHDS/ODKAggregate
* use MySQL
* don't set up SSL certificate (for now?)
* use port 8080
* use IP your host name, like bioko-cims-test.rcg.usm.maine.edu
* use database credentials odk:odk
* use database name odk_prod
* use instance name like "Bioko CIMS test server at USM RCG"
* give an admin username to log in with like openhds

The installer simply built a configured ODKAggregate web application bundled as a Web ARchive (war). Next, we need to deploy it to our Tomcat server.

    # Deploy the ODK Aggregate Web App
    cp -f "~/OpenHDS/ODKAggregate/ODK Aggregate/ODKAggregate.war" ~/OpenHDS/openhds-tomcat/webapps/
    
    # Initialize the ODK Database (it doesn't do it automatically)
    mysql -uodk -podk -e "DROP DATABASE IF EXISTS odk_prod"
    mysql -uodk -podk -e "CREATE DATABASE odk_prod"
    
    # Restart Tomcat (if needed)
    cd ~/OpenHDS/openhds-deployment-helpers
    ./restart-openhds-tomcat.sh

#### Upload Forms to ODK Aggregate

In the CIMS Bioko system, ODK Aggregate currently handles all communication requests from the ODK Collect mobile application on the mobile devices. Collect is used for all direct data collection activities, such as upload/download of forms and entering data. Correct operation of the system requires specific form definitions to be available in Aggregate.

To upload the required form definitions, visit ODK Aggregate using a web browser. On your system, it will likely be available at http://localhost:8080/ODKAggregate.

_**Note: the first time you log in to ODKAggregate from your browser, you need to use the admin username you supplied to the  wizard.  The default password is "aggregate".  You should change this password immediately.**_

To work correctly, the forms need to have values interpolated.

    # Pre-process the form definitions (values need to be substituted into the forms)
    cd ~/OpenHDS/mobile-forms
    mvn package 

_**Note: If you received the an error like “HTTP Status 400 - Form did not specify a Form ID. For information on Form ID please check the Open Data Kit FAQ” while uploading forms, ensure you ran the above command and that you selected the forms from target/classes and not src/main/resources.**_

Next, we upload all of the XML files in mobile-forms/target/classes/ using the Aggregate web interface:

* Click on the 'Form Management' tab
* Click 'Add New Form'
* Choose a form definition, such as ~/OpenHDS/mobile-forms/target/classes/individual.xml
* Click 'Upload Form'

_**Note: When uploading files, you need them on your local machine. Be sure that you have cloned the mobile-forms repository locally and have pre-processed them as described above.**_

### Installing Mirth

    # Download the Mirth Installer (take the latest version)
    cd ~/OpenHDS
    # wget http://downloads.mirthcorp.com/connect/3.1.0.7420.b1421/mirthconnect-3.1.0.7420.b1421-unix.sh
    #chmod +x mirthconnect-3.1.0.7420.b1421-unix.sh
    
    # Run the Mirth Installer in Console Mode
    sudo ./mirthconnect-3.1.0.7420.b1421-unix.sh -c

In the installer, make sure you do the following:

* Install to ~/OpenHDS/Mirth
* Uuse web start port 8081
* Use Administrator port 8443
* Put application data at ~/OpenHDS/MirthAppData
* Put logs at ~/OpenHDS/MirthAppLogs
* Do install service
* Don't start manager

#### Configure Mirth to use MySql

    # Stop the mirth service (if running)
    sudo service mcservice stop

Next, configure the service to use MySQL by editing ~/OpenHDS/Mirth/conf/mirth.properties to have the following:

    # Configure Mirth to use MySQL for its backend database
    database = myslq
    database.url = jdbc:mysql://localhost:3306/mirthdb
    database.username = mirthdb
    database.password = mirthdb

After you are done editing, start the Mirth service again:

    # Start the Mirth service, now should use MySQL
    sudo service mcservice start

If the service doesn't start, check that you didn't mistype something in the configuration file and restart the service.

#### Install Mirth Connect Administrator

To administer Mirth, you need run the Mirth Connect Administrator application.

* Direct your web browser to Mirth http://localhost:8081
* Click "Launch Mirth Connect Administrator" to download the JNLP file
* Open the JNLP file to install and run Mirth Administrator

In some cases, you may need to launch the application from the command line. Be sure to use the Oracle version of Java Web Start. Mirth is incompatible with other versions.

    # Run Mirth Administrator manually using Java Web Start
    cd ~/Downloads
    javaws webstart.jnlp

Once you are running the application, log in with default credentials (username admin, password admin).

#### Configure Mirth

Once you have logged in using Connect Administrator, you will perform the following:

* Create a new user (username openhds, specify your own password)
* Configure the mirth channels for OpenHDS

_**Note: When uploading files, you will need them on your local machine. Be sure that you have cloned the mirth-channels repository locally.**_

Mirth doesn't do anything for us by default. So that mirth actually does something, we need to add a channel definition that tells Mirth how to bridge ODK and OpenHDS.

The first step is to install a global script that contains configuration for the channel definition we will add later: 

* On the left, click Channels -> Edit Global Scripts -> Import Scripts
* choose ~/OpenHDS/mirth-channels/src/main/resources/global-scripts.xml
* On the left, click Save Scripts

_**Note: You may have to edit the script after saving to reflect any alternative passwords you used, such as for the mirth_odk MySQL user.**_

Next we add a code template that adds a function. The channel definition we add next references this function to converting a database records to XML:

* On the left, click Channels -> Edit Code Templates -> Import Code Templates -> 
* choose ~/OpenHDS/mirth-channels/src/main/resources/code-templates.xml
* On the left, click Save Templates

Finally, we can import channel definition:

* On the left, click Channels -> Import Channel
* choose ~/OpenHDS/mirth-channels/src/main/resources/Census Events.xml
* On the left, click Save Changes

This only adds the channel definition, it does not enable it. You need to explicitly deploy it for the changes to take effect (which we will do later).

Recent versions of mirth now require importing 'global scripts' explicitly as dependencies. I presume that this is to allow better management of the global namespace. If you're running mirth 3.4 or later, you can setup the dependency by:

* Navigating to Channels->Census Events in the administrator app
* Click the button labeled 'Set Dependen...' under 'Channel Properties'
* Under 'Code Template Libraries' tab, check the checkbox for the library containing the 'Result Set to XML' script
* Under 'Library Resources' tab, select 'Channel' from the tree and check the checkbox for '[Default Resource]'

This should expose the `resultSetToXml` function to the channel scripts. You should then be ready to deploy the channel. This is necessary when changing the channel or any of its dependencies, such as the global script or code templates.

* On the left, click Channels -> Redeploy All
* On the left, click Dashboard -> Redeploy All

Before you exit the Administrator application, you must configure the channel to limit storage usage. This is important when running mirth as a long-running installation or when processing a large number of messages, since it can fill the entire disk with message content and metadata.

First, we configure mirth to automatically prune data older than a month:

* On the left, click Settings
* Choose the Data Pruner tab
* Under Schedule, clock Daily
* Under Prune Settings choose:
    * block size = 0
    * prune events = yes
    * prine event age = 31 days
* On the left, click  Save

### Install OpenHDS

Before we can run OpenHDS we need to populate the database with an initial dataset:

    # Stop Tomcat
    cd ~/OpenHDS/openhds-deployment-helpers
    ./stop-openhds-tomcat.sh
    
    # Initialize the OpenHDS Database
    ./database/sample-data/run-me.sh

After seeding the data, we can build and deploy OpenHDS to the local Tomcat instance:

    # Build OpenHDS Server and deploy it to Tomcat (assumes Tomcat is still stopped)
    cd ~/OpenHDS/openhds-deployment-helpers
    edit config/database.properties to match your database properties
    ./save-xml-update-and-redeploy-openhds.sh
    ./update-and-redeploy-openhds.sh

    # Start Tomcat
    ./restart-openhds-tomcat.sh

If successful, you should be able to visit the server using a web browser at the URL such as http://localhost:8080/openhds.

## Tablet Setup

With a working server installation you should now be able to configure and run a working tablet.

A few important notes:

1. Tablet supervisor is an OpenHDS server user (login requires network access to server)
3. Using Preferences, configure openhds-tablet to point at http://host:port/openhds 
4. Login as a supervisor on the tablet (needed to lookup user/pass from openhds database)
5. 'Sync All' to download field workers and location information to the tablet
6. Once field workers are downloaded, you can login as one (login does not require network access)

ODK Collect must be installed along-side openhds-tablet, and you need to configure it to point to the ODK Aggregate server in General Settings>Configure platform settings. Download forms by opening the ODK Collect application and using 'Get Blank Form’ to download the reference forms required by openhds-tablet.