# Stack
The project is build using Microsoft .Net core v-3.1, and react, with a PostgreSQL Timescale database. For deployment of the project, docker is used, with nginx for serving the frontend application.

# Program dependencies and requirements
We list the required software for running this application, with links for where to download these.
## .NET core 3.1
The backend is build using .Net core version 3.1, and this is needed for running the application development server, and for compiling the release version for deploying the backend with docker.
The required software can be downloaded from [here](https://dotnet.microsoft.com/download/dotnet/current).
## Node
Node is required for running the frontend part of the project. For development of the project, the current (10.2020) lts version of node was used. This is, at the time of writing version v12.19.0, with the package manager npm of version 6.14.8.
The required software can be downloaded from [here](https://nodejs.org/en/download/).
## Timescale / PostgreSQL
TimescaleDB is the selected database for this project. This can be downloaded from [here](https://docs.timescale.com/latest/getting-started/installation/). But it is recommended to run this through docker using the image: timescale/timescaledb:latest-pg12. The documentation on the timescale db has a simple explanation of how to do this, along with installation on different sported systems.

## Docker
Docker is used for several aspects of the application. It is used in deployment of the application by creating images of the compiled code of both frontend and backend. It is also used for running the database as this is convenient for development purposes. The docker web-page has all nessesary information for installation of docker on different systems, and use of docker. This can be found [here](https://www.docker.com/).

## Azure
The project requires an azure account for configuring login through azure.

## Python
Python v3.6+ is needed for running the python program for automatically populating the database with som test data. This is to simplify the testing process of the program.

# Running in development
The application can run or be deployed in development state with the use of development servers on your local machine. We will show how to run the application both with development server and setting it up with the use of docker.



## Configuration

### **Azure configuration** 
The azure configuration is done in the [azure portal](https://portal.azure.com/#home).
We will now show how to set up projects for verification with azure.
First, select `Azure Active Directory`, to get to the portal.
- image 1

#### **Groups**
Under the `Groups` tab to the left we will need to create 3 new groups. This is done with the `new group` button at the top.
These groups must be of type ``security``, and the names are listed below.
1. Customer
2. Engineer
3. Researcher

#### **Users**
For the application to be accessable, users must first be invited.
Select the tab `Users`. create a new user with the `New user` button.
Select the `Invite user` and enter the name and email of the user.
After this, the user groups needs to be added. Under `groups and roles` add groups to users.
To access all features of the application you should add all the groups to the user.

#### **Register API application**
We then need to register the API application.
Select the tab `App registrations` to the left.
Register the new app with the `New Registration` button at the top. 

This will be the API-application registration. Register a name, single tenant, and no redirect URI.

We then need to expose the api. This is done at the `Expose an API` inside the newly registeded application.
Here we need to add the nessesary scopes of the application to allow for access to the api.
When prompted for the `Application ID URI` select the default.
We will add two scopes; scope names `access_as_user` and `User.Read`.
Select `Admins and Users` under "Who can consent?".

#### **Register client application**
We will register a secound application for this to work. This time it is the client application.
Select a name, single tennant and no redirect uri.

We will now registed the redirect uris.
This is done under the `Authentication` tab.
For running the application on localhost, add the redirect uri `http://localhost:3013/` and `http://localhost:3013/auth.html`.
When this is done, we need to allow for access token. Scroll down on the page and check the `Access token` checkbox under `Implicit grant`.
Then change the supported account types from single tenant, to multitenant.

We then need to add API-permissions for the client application.
Select the `API permissions` tab, and use the `Add a permission` button at the top. 
Under `APIs my organization uses` select the API application created above and allow for `access_as_user` and `User.Read` permissions.
When this is done, be shure to grant the permissions with the `Grant admin consent` button next to the `Add permissions` button.


We then need to configure the token. Select the `Token configuration` tab. 
Use the `Add groups claim` button to add the user groups as claims in the token.
Select `Security groups` and save.

When this is done, all needed values for configuring Azure authentication is created.
These will be refferences in the `Frontend config` and `Backend config` sections later.



### Database config
The database should not need any more configuration if serving with docker.

### Frontend config
The frontend configuration is the same for development and production.
The configuration is done in the `appsettings.json` file under `frontend/src/src/appsettings.json`.

The `apiUri` defines the location of the backend API. By following this guide, this will be at `http://localhost:5000`.

The `AAD` defines the azure configuration. These values were configured in section [Azure configuration](###Azure-configuration).
The Azure config values are explained in the `Azure configuration` section above.
- `ClientId` is the value of the client id of the client application registered.
- `Authority` is composed of `https://login.microsoftonline.com/`, followed by the client application `TennantId`.
- `RedirectUri` is the same as deffined in the client application. If the guide above is followed this should be `https://localhost:3013`.

- `Scopes` should be a list of the registered API application from azure. In this case this is the `Application ID URI` of the API application, followed by the scopes `user.read` and `access_as_user`. An example of this is given here: `api://0ea5e8ad-2ac5-4ea4-bb39-74213a21e4f4/user.read`.


### Backend config
For the backend to run as it is suposed to, there needs to be a few changes done to the application settings.
Under the `src` directory at `backend/src` there are two config files, the `appsettings.json` and the `appsettings.Development.json` files.
The first is the config file for the application when running in production or compiled for release. The secound is used when the api is running in development. If the development config file is missing data, it will default to the values in the `appsettings.json` file.

The variable ``DatabaseConnectionString`` under ``DatabaseConfig`` needs to be altered to connect to the database configured. Such a connection string should be on this format: ``Host=<databaseHost>;Username=<username>;Password=<password>;Database=<databaseName>``.
A database served on the local machine would give the connection string: ``Host=localhost;Username=postgres;Password=password;Database=fishfarm``. (Se [Database](##Database))

The values of `AAD` is the azure configuration.
These values comes from the API project defined under the [Azure config](###Azure-configuration) section.
- `ResourceId` is the value of `Application ID URI` from azure.
- `TenantId` is the value of `Directory (tenant) ID` from azure.


## Database
The database can be served by installing Timescale on the development machine, or through docker.
It is up to you what you with to use, but this tutorial is going to show how to do this with docker in a few easy steps.
1. Create the docker container of timescale db
(This creates the init the database and creates a superuser postgres with password "password", + exposes the default postgress port 5432)

    ``
    docker run -d --name timescaledb -p 5432:5432 -e POSTGRES_PASSWORD=password timescale/timescaledb:1.7.4-pg12
    ``
2. When the container is created, hook into the container to run psql command and create a new database 'FishFarm'.

    `` docker exec -it timescaledb psql -U postgres -c 'CREATE DATABASE FishFarm;' ``

3. For using the database, a user with access is needed. We will here use the default superuser. This is not recommended for a production case, but will work great in our prototype application.

4. We then need to create the data tables. The tables are defined in the `database.sql` file under `backend/src/Database/database.sql`. We use this sql script for creating the tables. The `database.sql` file should be in the current directory of the interactive terminal used for this. Then run the command below to create the needed tables.

    `` docker exec -i timescaledb psql -U postgres -d fishfarm < database.sql ``

    *NB! This command will  not work in powershell natively. I sugguest using "WLS" or "CMD" to run this command on windows. This is because the piping method "<" is not supported in powershell.*

When this is done, the database fishfarm should be available at `localhost` port `5432`, with the needed tables created.

To create a test database, repeat step 2 - 4 with the database name ``fishfarmtest`.

## Backend
The backend application is located under the backend directory.
It is developed using .Net version 3.1, and this is therefor needed to run the backend.
To run the backend, run the commands given below when located in the `backend` directory of the project.
1. ``dotnet restore``
2. ``dotnet watch --project src/ run``

This starts the development server of the backend, serving the GraphQL api with `http` at [http://localhost:5000](http://localhost:5000) and `https` at [https://localhost:5001](https://localhost:5001) by default.

The api also serves a web interface with endpoint documentation and interaction. This can be accessed at the `/playground` path, [http://localhost:5000/playground](http://localhost:5000/playground).


## Frontend

The frontend application can be run locally with the react development server. For this, the Node and npm software is required.
To run the development server, run the commands given below.
1. ``npm install --save``
2. `` npm start ``

When this is done, the frontend client is hosted localy at post `3013`, found at [http://localhost:3013](http://localhost:3013).


# Deploy in production
The project deployment was accomplished through the use of docker.

## Configure
### Azure
The azure config is the same as in the development configuration, without the exception of the return path.
The return uri must be configured for the system where the project is deployed. Se [Register API application](####Register-API-application) under dev config for how to do this.

### Nginx
The frontend is served with nginx and docker. The configuration of nginx is done through one of the two ``.conf`` files in the ``nginx`` directory.
The ``nginx.localhost.conf`` adds a nginx configuration for serving the react frontend over http.
The ``nginx.prod.conf``configures nginx to serve the frontend client over https, and thus needs the correct ssl certificates that we do not supply here.

### Backend and frontend
The frontend and backend applications need to be configured in the same way as for deploying in development. The backend configuration is done through the ``appsettings.json`` file under ``./backend/src``, and the frontend is configured as in development.
Check this [here](##Configuration).

### Docker
For configuration of the created docker images, the two dockerfiles can be configured, but this is not nessesary.
The creation and start of the containers are configured with the ``docker-compose.yml`` file at root level.

The frontend docker image compositioin can be configured as `Dockerfile.frontend.prod` under the `frontend/` directory.

The backend docker image compositioin can be configured as `Dockerfile.backend.prod` under the `backend/` directory.

With the current configuration the frontend will be served with nginx at port 3013, and the backend will be served at port 3014.


## Build release versions
### Backend
To deploy the backend, we first compile the project for production. This is done in two simple steps with the commands below. (Assumes the current directory is `backend/src/` )
1. ``dotnet restore``
2. ``dotnet publish -c Release``

This results in compiling the project for deployment, and the build files can be found under `backend/src/bin/Release`.
### Frontend
To deploy the frontend with nginx we need to compile the react application. This is done with two simple commands, as shows below. (Assumes the current directory is `frontend/src/` )

1. ``npm install``
2. ``npm run build``

The result of this compilation is the compiled project at `frontend/src/build`. 
## Dockerize and deploy
When both the backend and frontend are compiled, we can use docker to build images for these two services.
The docker images to be compiled is defined in different "dockerfile" files.  

The backend application is based on the .Net docker image ``mcr.microsoft.com/dotnet/core/aspnet:3.1`` and uses the compiled files from the publish command above.

The frontend image use the Nginx image ``nginx:1.16.0-alpine``. The nginx configuration used can be found under the nginx directory. This config file is used as the config file for nginx hosted with docker.

The backend can be served with docker as defined under the development section. See [here](#Database).

We build and deploy the frontend and backend locally using docker-compose.
The file ``docker-compose.yml`` contains the configuration of the compose.
The images are built with the command `` docker-compose up -d --build ``.

When this is done, the application should be available. The frontend at [http://localhost:3013](http://localhost:3013) and the backend at [http://localhost:3014](http://localhost:3014) by default.

# Populating the application with data
To test the application, there were created a python script for populating the database with some metadata.
This is done with a python script located under `backend/scripts/metadata`.
The data files for this script to run is supplied in the `data` sub-directory.
The python dependencies are defined in the `requirements.txt` file.
