# JRuby Windows Install Guide

# Hardware Requirements

### Web Server running 2008 IIS:

* 1 processor with at least 2 cores
* At least 4 GB of RAM
* Minimal drive space needed, assuming proper log rotation policies are in place

### App Server(s) running JRuby:

* 2 processors with at least 2 cores
* At least 8 GB of RAM
* Minimal drive space needed, assuming proper log rotation policies are in place

### DB Server(s) running MySQL:

* 2 processors with at least 2 cores
* At least 8 GB of RAM
* At least 25 Gb devoted to MySQL databases and logging, assuming proper log rotation policies are in place

### If running on one server (configuration not recommended for production use):

* 4 processors with at least 2 cores
* At least 16 Gb of RAM
* Recommended 75 Gb of drive space allocated to handle logs and database

# Software Requirements

## Common Components

### MySQL Database
[MySQL](http://www.mysql.com/ "MySQL") 5.1 or later should be available for both development and production environments.

A custom application user with read/write and create table permissions should be configured.

### JDBC Driver for MySQL
The [MySQL Connector/J](http://www.mysql.com/downloads/connector/j/ "MySQL Connector/J") should be downloaded in both development and production environments and added to the System %CLASSPATH%.

## Development/Build Environment

### JDK

The [Java SE Development Kit 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html "Java SE Development Kit 7") is used to build several of the gem dependencies. %JAVA_HOME% should be set to the JDK path in both User and System environment variables.

### JRuby
[JRuby](http://www.jruby.org/download "JRuby") 1.7.1 or greater is used to directly start the development web server, run database script commands, execute worker tasks, and generate the production WAR file.  It can also be used for debugging issues (through pry) if necessary.

The JRuby \bin directory should be included in the user %PATH% environment variable to allow commands to be run.

## Production Environment

### JRE
The [Java SE Runtime Environment 7](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html "Java SE Runtime Environment") is necessary for the application server.

### Web Application Server
Any Java Servlet container should be suitable; for this install guide, [Apache Tomcat 7](http://tomcat.apache.org/download-70.cgi "Apache Tomcat 7") was used.  Two separate instances were installed (on ports :8080 and :8081) to house each application on ROOT.

# Development/Build Setup

###### Please Note: This guide assumes that the “Admin” and “Public” source packages have been downloaded and extracted to a convenient directory.  From this point forward, this guide will reference the “Admin path” and the “Public path” when explaining steps necessary to proceed.

## Environment Setup

### Admin Site and Shared Configuration

Upon fulfilling the Software Requirements listed in the previous section, open a Command Prompt and navigate to the Admin path.  Ensure the JRuby installation is working correctly:

`jruby –v`							(should result in a version string) 

Install the Bundler gem:

`jruby -S gem install bundler`

Instruct JRuby to download all necessary gems for the application:

`jruby -S bundle`

Once this task has completed, proceed to copy the \config\database.yml.example file located in the Admin path to \config\database.yml and modify:

```yml
development:
  adapter: jdbcmysql   						(for the jdbc adapter)
  encoding: utf8
  reconnect: false
  database: comment_tool_app_development
  pool: 5
  username: example_username					(credentials for user
  password: example_password					created in MySQL setup)
  # socket: /opt/local/var/run/mysql5/mysqld.sock		(comment out)
  host: hostname					        (host if not local, "localhost" not valid)
  port: ####							(if not the MySQL default of 3306)
```

Repeat the process for \config\mailer_settings.yml.example:

```yml
development:
  raise_delivery_errors: true
  default_url_options: { host: 'ctacorp.com' }			(replace for your org)
  delivery_method: :file
  file_settings: { location: "tmp/mails/development" }
```

In this case, the application will spool delivered emails as text files to the Admin path \tmp directory for testing purposes.  More configuration options are available in the [official ActionMailer documentation](http://api.rubyonrails.org/classes/ActionMailer/Base.html#label-Configuration+options "ActionMailer::Base").

Also take a moment to review the \db\seeds.rb in the Admin path; at the end of the file, the system administrator account credentials are defined.

After configuration, create the development database by running the following command:

`jruby -S rake db:create db:migrate db:seed`

### Public Site Configuration

Copy the \config\database.yml file from the Admin path into the \config directory of the Public path.   Nothing in this file should be modified.

In the Public path, copy \config\app_config.yml.example to \config\app_config.yml and verify:

```yml
development:
  host: localhost:3000
```

This configuration controls the JavaScript widget functionality of the Public site and should not need to be modified for development purposes if these instructions are followed as written.

## Development Run

### Starting the Admin Application and Workers

To run the App website in development mode, you will need three Command Prompt windows open to the Admin path.  Run each of the following commands in one of the Command Prompt windows:

`jruby -S rails s webrick -p 3001`			(runs the Admin site on port :3001)

`jruby -S rake jobs:work`				(starts the delayed jobs worker)

`jruby -S rake nightly_rules:process`			(processes nightly rules)

You may now navigate a local web browser to http://127.0.0.1:3001 to visit the Admin site.
Starting the Public Survey Site
You will need one Command Prompt open to the Public path.  Run this command to start the Public site:

`jruby -S rails s webrick -p 3000`			(runs the Public site on port :3000)

You may now navigate a local web browser to http://127.0.0.1:3000 to visit the Public surveys site. 

## Building the Production WARs

### Setup

The gem dependencies utilized by the VOC tool include the [Warbler](https://github.com/jruby/warbler "Warbler") gem.  This gem will package all necessary files and scripts into a WAR to be deployed in a Java Servlet container.

Prior to building the WARs for production use, the configuration files must be revisited.

Within the Admin package, ensure that the \config\database.yml and \config\mailer_settings.yml files contain "production:" keys with appropriate settings for your environment, referencing online documentation as necessary.

Within the Public package, ensure that the \config\app_config.yml file contains a "production:" key and the host value is set appropriately to the server and/or port of the production Public site.

### Execution
After completion of the production configuration, WARs are individually generated from the Admin and Public root paths with the command:

`jruby -S warble war`
 
# Production Deployment

## Deploying the WAR Files

The WAR files may be placed in any Java Servlet container, but they expect to be a root URL (sub paths are not supported at this time unless they're virtual.)

## Creating the Production Database

A Windows batch script has been provided within the unpacked Admin WAR path in the WEB-INF directory.  Run war_db_migrate.bat to create, load, and seed the production database.

Once the production database has been created, both applications should respond successfully to requests on their configured ports.

## Starting the Jobs Worker

A Windows batch script has been provided within the unpacked Admin WAR path in the WEB-INF directory.  Run war_jobs_worker.bat to start a single instance of the jobs worker process.  (Can be running multiple times concurrently.)

## Starting the Nightly Rules Processor

A Windows batch script has been provided within the unpacked Admin WAR path in the WEB-INF directory.  Run war_nightly_process.bat to start a single instance of the nightly rule processor task.  (Can be running multiple times concurrently.)

# Recommended Testing

For the main portion of the functionality:

* Log into the admin application using the sysadmin credentials.
* Manage sites -> create a new site
* Create a survey, specifying the site just created
* Add a couple of questions
* Publish the survey
* Hit the public url, newly-published survey should appear
* Click it, take the survey, submit
* In the admin application, go Home
* Click the name of the survey to reach View Responses
* The posted response should show up here no more than 30 seconds later (refresh)

For the nightly process:

* Log into the admin application
* Go to View Responses for the survey you've set up
* Select Manage Rules
* Create a new rule
* Set the Type to Email notification
* Make sure the Nightly checkbox is selected
* Choose criteria; pick something you can easily do by answering your survey again
* Fill in appropriate Email details
* Save the rule
* Visit the public url and take the survey, fulfill the criteria
* By default the nightly process run time is 2AM; wait or manipulate the clock to cross this threshold
* You should receive an email (otherwise nightly process or mailer config need revisiting)
