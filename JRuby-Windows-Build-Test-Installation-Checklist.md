# Build/Test Installation Checklist

## Download Software Requirements (variable)
Please Note: Approximate file sizes are provided in this section. Download times should be extrapolated from available bandwidth.

### MySQL Database
http://www.mysql.com/downloads/installer/ (~209MB)

MySQL Community Server provides an all-in-one Windows installer.  This is the easiest way to install a collocated copy of MySQL and JRuby.

### Java SE Development Kit
http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html (~90MB)

### JRuby
http://www.jruby.org/download (~12MB)

The Windows Executable version without the JRE is the easiest install method.

### JDBC Driver for MySQL
http://www.mysql.com/downloads/connector/j/ (~4MB)

### Git
http://code.google.com/p/msysgit/downloads/list?q=full+installer+official+git (~15MB)

  Git is required to retrieve the projects from Github.

### Apache Tomcat 7
http://tomcat.apache.org/download-70.cgi (~9MB)

ZIP file or Windows Service Installer downloads are both valid options. ZIP file requires launching .bat scripts to control the server; Windows Service Installer provides a toolbar icon.

## Install Software Requirements (~40m)

### MySQL Database
(~15 minutes, includes configuration at install time)

### Java SE Development Kit
(~10 minutes)

### JRuby
(~5 minutes)

### JDBC Driver for MySQL
(~5 minutes)

### Git
(~5 minutes)

## Configure Software Requirements (~20-25m)

### Java SE Development Kit
(~5 minutes)

### JRuby
(~5 minutes)

### Apache Tomcat
(~10-15 minutes to configure two instances running on separate sets of ports)

## Download Projects from Github (variable)

### Admin Application
(~25MB)

### Public Application
(~5MB)

## Configure Projects (~35m + variable)

Please Note: Steps should be repeated for each, unless noted otherwise.

### Bundle Gems
(~5 minutes, ~60MB)

### Configure Database
(~5 minutes, copy to second project)

### Configure App Config
(~5 minutes, copy to second project)

### Configure Mailer
(~5 minutes, copy to second project)

### Edit DB Seeds (Admin App only)
(~5 minutes)

### Generate and Seed Database (Admin App only)
(~5 minutes)

## Development Mode Run (~15m)

### Start Admin Webrick Server
(Negligible)

### Start Jobs Worker
(Negligible)

### Start Nightly Rules Processor
(Negligible)

### Start Public Webrick Server
(Negligible)

## Verify Development Mode Operation (~15m)

* Log into Admin Application on Rails port
* Create a Site
* Create a Survey
* Add a Question
* Publish the Survey
* Visit Public Application on Rails port
* Select Published Survey
* Submit
* View Responses in Admin Application

## Build Test WARs (Each, ~25m total)

### Revisit and Review Production YML Settings
(~15 minutes, copy to second project)

### Run Warble
(~5 minutes)

## Deploy Test WARs (Each, ~15m total)

### Rename WAR to ROOT.war
(Negligible)

### Move ROOT.war to Tomcat Instance Webapps Directory
(~5 minutes)

While hot deploy is a Tomcat feature, practice has been to stop Tomcat and remove the existing ROOT folder in /webapps prior to deploying the new WAR.

### Start/Restart Tomcat Instance
(Negligible)

### Create the Production Database
(~5 minutes, Admin App only)

### Start the Jobs Worker(s)
(Negligible)

### Start the Nightly Rules Processor
(Negligible)

## Verify Test Mode Operation (~15m)
* Log into Admin Application on Tomcat port
* Create a Site
* Create a Survey
* Add a Question
* Publish the Survey
* Visit Public Application on Tomcat port
* Select Published Survey
* Submit
* View Responses in Admin Application
