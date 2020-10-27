# Stack
The project is build using Microsoft .Net core v-3.1, and react, with a PostgreSQL Timescale database. For deployment of the porject, docker is used, with nginx for serving the frontend application.

# Program dependencies and requirements
We list the required software for running this application, with links for where to download these.
## .NET core 3.1
The backend is build using .Net core version 3.1, and this is needed for running the application development server, and for compiling the release version for deploying the backend with docker.
The required software can be downloaded from [here](https://dotnet.microsoft.com/download/dotnet/current).
## Node
Node is required for running the frontend part of the project. For development of the project, the current (10.2020) lts version of node was used. This is, at the time of writing version v12.19.0, with the package manager npm of version 6.14.8.
The required software can be downloaded from [here](https://nodejs.org/en/download/).
## Timescale
TimescaleDB is the selected database for this project. This can be downloaded from [here](https://docs.timescale.com/latest/getting-started/installation/). But it is recommended to run this through docker using the image: timescale/timescaledb:latest-pg12. The documentation on the timescale db has a simple explanation of how to do this, along with installation on different sported systems.

## Docker
Docker is used for several aspects of the application. It is used in deployment of the application by creating images of the compiled code of both frontend and backend. It is also used for running the database as this is convenient for development purposes. The docker web-page has all nessesary information for installation of docker on different systems, and use of docker. This can be found [here](https://www.docker.com/)

## Azure
The project requires an azure account for configuring login through azure.

# Deploy in development
The application can be deployed in development state with the use of development servers on your local machine.
## Database
The database can be served by installing Timescale on the development machine, or through docker.
No matter what is used to serve the database, a few steps are required before the database can be used with the rest of the application.
1. Create a new database for storing the data and tables. This can be done with the command: ``CREATE database <DB-Name>``.
2. When the database is created the new tables needs to be created. The tables and columns are defined in the ``database.sql`` file. Run this file in order to create the tables. The file can be run either through the use of the ``psql`` command-line tool, or by running the contents of the ``database.sql`` file with sql commands from one of several different tool. One such tool is: [PostgreSQL](https://marketplace.visualstudio.com/items?itemName=ckolkman.vscode-postgres) in ``Visual Studio Code``.
3. When the database and its tables are created, a user with access to the database is needed. The default superuser ``postgres`` is one such user, but it is also possible to create your own as long as it has the correct access.
With this the database configuration is completed. If you do not know how to accomplish some of the steps over due to a lack of experience with SQL, [the official docks for TimescaleDB](https://docs.timescale.com/latest/introduction) can be of help.

## Backend
- dir -> ./backend

The backend can be deployed locally in development using .Net. To accomplish this, the shell scripts ``ServerStart.bat`` and ``ServerStart.sh`` can be used for this (depending on the operating system). This require .Net core 3.1 to be installed on the system.
This should launch the api on localhost, port 5000 for http, and 5001 for https by default.

Start dev server
1. ``dotnet restore``
2. ''dotnet watch --project src/ run''

### Required configuration of settings
For the backend to run as it is suposed to, there needs to be a few changes done to the appsettings files under the ``src`` directory.
The variable ``DatabaseConnectionString`` under ``DatabaseConfig`` needs to be altered to connect to the database configured over. A such connection string should be on this format: ``Host=<databaseHost>;Username=<username>;Password=<password>;Database=<databaseName>``, given that PostgreSQL is served over the default port 5432 on the host. An example of a connection string is: ``Host=localhost;Username=testuser;Password=testpassword;Database=fishfarm``.

The same config file must edit the config of the ``AAD`` configuration as well. This is the required configuration used for enabling authentication of the api through azure authentication.
The ResourceId and TenantId needs to be configured. ResourceId should be on the form: `` "api://<clientId>" ``.
Where to acquire these values is explained in the Azure sub-section below.

## Frontend
- dir: ./frontend/src

The frontend application can be run locally with the react development server. For this, the Node and npm software is required.
1. First install the required node packages for the project. This is done with the command ``npm install --save``
2. Start the react development server to serve the client at port 3013, using the command `` npm start ``

When this is done, the frontend client can be found at ``http://localhost:3013``
### Required configuration of settings
The client application connects to the api. This connection is defined as 
TODO: How to best configure frontend so it is only nessesary one place. API connection string and Azure auth config.

## Azure 
TODO: How was the configuration done in azure for this project, and how do you reproduce it?




# Deploy in production
The project deployment was accomplished through the use of docker.

## Configure
### Nginx
The frontend is served with nginx and docker. The configuration of nginx is done through one of the two ``.conf`` files in the ``nginx`` directory.
The ``nginx.localhost.conf`` adds a nginx configuration for serving the react frontend over http.
The ``nginx.prod.conf```configures nginx to serve the frontend client over https, and thus needs the correct ssl certificates that we do not supply here, as they are domain spesific.
For spinning up the client on the localhost, the first of the configurations is preffered.

### Backend and frontend
The frontend and backend applications needs to be configured in the same was as for deploying in development. The backend configuration is done through the ``appsettings.json`` file under ``./backend/src``, and the frontend is configured as in developemnt.
For what to configure, look under deploying in development.

### Docker
For configuration of the created docker images, the two dockerfiles can be configured, but this is not nessesary.
The creation and start of the containers are configured with the ``docker-compose.yml`` file at root level.
If this is left as it, the frontend will be served as a container at port 3013, and the backend will be served at port 3014.


## Build release versions
**Before boulding the the release versions of the code, the applications should be configured.**
### Backend
To deploy the backend, we compile the project for production. This is done in two simple steps:
1. Restore the nuget packages of the application using ``dotnet restore``
2. Compile a release version of the project using the command ``dotnet publish -c Release``
This will result in a ``bin/Release`` directory with the build files.
### Frontend
We then need to compile the frontend application. This is also done in two steps.
1. Installing the needed packages for the application using the command ``npm install``.
2. Build the release version using the command ``npm run build``
This results the build of the frontend application with the compiled frontend under the ``build`` folder.
## Dockerize and deploy
When both the backend and frontend is compiled, we can use docker to build images for these two services.
The docker images to be compiled is defined in different "dockerfile" files.  

The backend application is based on the .Net docker image ``mcr.microsoft.com/dotnet/core/aspnet:3.1`` and uses the production compiled files from the publish command above.

The frontend image use the Nginx image ``nginx:1.16.0-alpine``. The nginx configuration used can be found under the nginx directory. This config file is used as the config file for nginx hosted with docker.

We build and deploy these locally using docker-compose.
The file ``docker-compose.yml`` contains the configuration of the compose.
The images are built with the command `` docker-compose up -d --build ``.

# Populating the application with data
To test the application, some data should be loaded into the application. To accomplish this, a python script has been written to ease this process.
This application **...TODO: What does this script do?**
