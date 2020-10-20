# Installation guide

## Stack
The project is build using Microsoft .Net core v-3.1, and react, with a PostgreSQL Timescale database. For deployment of the porject, docker is used, with nginx for serving the frontend application.

## Program dependencies and requirements
We list the required software for running this application, with links for where to download these.
### .NET core 3.1
The backend is build using .Net core version 3.1, and this is needed for running the application development server, and for compiling the release version for deploying the backend with docker.
The required software can be downloaded from [here](https://dotnet.microsoft.com/download/dotnet/current).
### Node
Node is required for running the frontend part of the project. For development of the project, the current (10.2020) lts version of node was used. This is, at the time of writing version v12.19.0, with the package manager npm of version 6.14.8.
The required software can be downloaded from [here](https://nodejs.org/en/download/).
### Timescale
TimescaleDB is the selected database for this project. This can be downloaded from [here](https://docs.timescale.com/latest/getting-started/installation/). But it is recommended to run this through docker using the image: timescale/timescaledb:latest-pg12. The documentation on the timescale db has a simple explanation of how to do this, along with installation on different sported systems.

### Docker
Docker is used for several aspects of the application. It is used in deployment of the application by creating images of the compiled code of both frontend and backend. It is also used for running the database as this is convenient for development purposes. The docker web-page has all nessesary information for installation of docker on different systems, and use of docker. This can be found [here](https://www.docker.com/)

### Azure
The project requires an azure account for configuring login through azure.

## Deploy in development
The application can be deployed in development state with the use of development servers.
### Database
The database can be served by installing Timescale on the development machine, or through docker.
No matter what is used to serve the database, a few steps are required before the database can be used with the rest of the application.
1. Create a new database for storing the data and creating the tables. This can be done with the command: ``CREATE database <DB-Name>``.
2. When the database is created the new tables needs to be created. The tables and columns are defined in the ``database.sql`` file. Run this file to create the tables. The file can be run either through the use of ``psql`` commandline tool, or by running the contents of the database.sql file with sql commands from one of several different tool. One such tool is: [PostgreSQL](https://marketplace.visualstudio.com/items?itemName=ckolkman.vscode-postgres) in ``Visual Studio Code``.
3. When the database and its tables is created, there needs to exist a user with access to the database. The default superuser ``postgres`` is one such valid user, but it is also possible to create your own as long as it has the correct access.
With this the database configuration is completed. If you do not know how to accomplish some of the steps over due to a lack of experience with SQL, [the official docks for TimescaleDB](https://docs.timescale.com/latest/introduction) can be of help.

### Backend
- dir -> ./backend
The backend can be deployed locally in development using .Net. To accomplish this, the shell scripts ``ServerStart.bat`` and ``ServerStart.sh`` can be used for this (depending on the operating system). This require .Net core 3.1 to be installed on the system.
This should launch the api on localhost, port 5000 for http, and 5001 for https by default.
#### Required configuration of settings
For the backend to run as it is suposed to, there needs to be a few changes done to the appsettings files under the ``src`` directory.
The variable ``DatabaseConnectionString`` under ``DatabaseConfig`` needs to be altered to connect to the database configured over. A such connection string should be on this format: ``Host=<databaseHost>;Username=<username>;Password=<password>;Database=<databaseName>``, given that PostgreSQL is served over the default port 5432. An example of a connection string is: ``Host=localhost;Username=testuser;Password=testpassword;Database=fishfarm``.

The same config file must edit the config of the ``AAD`` configuration as well. This is the required configuration used for enabling authentication of the api through azure authentication.
The ResourceId and TenantId needs to be configured. ResourceId should be on the form: `` "api://<clientId>" ``

### Frontend
TODO:

### Azure 
TODO: