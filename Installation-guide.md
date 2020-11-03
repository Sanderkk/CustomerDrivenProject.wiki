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
## Timescale / PostgreSQL
TimescaleDB is the selected database for this project. This can be downloaded from [here](https://docs.timescale.com/latest/getting-started/installation/). But it is recommended to run this through docker using the image: timescale/timescaledb:latest-pg12. The documentation on the timescale db has a simple explanation of how to do this, along with installation on different sported systems.

## Docker
Docker is used for several aspects of the application. It is used in deployment of the application by creating images of the compiled code of both frontend and backend. It is also used for running the database as this is convenient for development purposes. The docker web-page has all nessesary information for installation of docker on different systems, and use of docker. This can be found [here](https://www.docker.com/)

## Azure
The project requires an azure account for configuring login through azure.

## Python
Python v3.6+ is needed for running the python program for automatically populating the database with som test data. This is to simplify the testing process of the program.

# Running in development
The application can run or be deployed in development state with the use of development servers on your local machine. We will show how to run the application both with development server and setting it up with the use of docker.

## Configuration

### Azure configuration 
TODO: How was the configuration done in azure for this project, and how do you reproduce it? Ask Turid

### Frontend config
The client application connects to the api. This connection is defined as 
TODO: How to best configure frontend so it is only nessesary one place. API connection string and Azure auth config.

### Backend config
For the backend to run as it is suposed to, there needs to be a few changes done to the appsettings files under the ``src`` directory.
The variable ``DatabaseConnectionString`` under ``DatabaseConfig`` needs to be altered to connect to the database configured over. A such connection string should be on this format: ``Host=<databaseHost>;Username=<username>;Password=<password>;Database=<databaseName>``, given that PostgreSQL is served over the default port 5432 on the host. An example of a connection string is: ``Host=localhost;Username=testuser;Password=testpassword;Database=fishfarm``.

The same config file must edit the config of the ``AAD`` configuration as well. This is the required configuration used for enabling authentication of the api through azure authentication.
The ResourceId and TenantId needs to be configured. ResourceId should be on the form: `` "api://<clientId>" ``.
Where to acquire these values is explained in the Azure sub-section below.

## Database
The database can be served by installing Timescale on the development machine, or through docker.
It is up to you what you with to use, but this tutorial is going to show how to do this with docker in a few easy steps.
1. Create the docker container of timescale db
(This creates the init the database and creates a superuser postgres with password "password", + exposes the default postgress port 5432)

    ``
    docker run -d --name timescaledb -p 5432:5432 -e POSTGRES_PASSWORD=password timescale/timescaledb:1.7.4-pg12
    ``
2. When the container is created, hook into the container to run psql commands. This is done with the command

    `` docker exec -it timescaledb psql -U postgres ``

3. When connected to postgres, create a new database where the data and models should be stored. We will create the database `FishFarm` using the following command

    ``CREATE DATABASE FishFarm;``

4. For using the database, a user with access is needed. We will here use the default superuser. This is not recommended for a production case, but will work great in our prototype application.

5. We then need to create the data tables. The tables are defined in the `database.sql` file under `backend/src/Database/database.sql`. We use this sql script for creating the tables. The `database.sql` file should be in the current directory of the interactive terminal used for this. Then run the command below to create the needed tables.

    `` docker exec -i timescaledb psql -U postgres -d fishfarm < database.sql ``

When this is done, the database fishfarm should be available at `localhost` port `5432`, with the needed tables created.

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
TODO: Add this

### Nginx
The frontend is served with nginx and docker. The configuration of nginx is done through one of the two ``.conf`` files in the ``nginx`` directory.
The ``nginx.localhost.conf`` adds a nginx configuration for serving the react frontend over http.
The ``nginx.prod.conf```configures nginx to serve the frontend client over https, and thus needs the correct ssl certificates that we do not supply here, as they are domain spesific.

### Backend and frontend
The frontend and backend applications needs to be configured in the same way as for deploying in development. The backend configuration is done through the ``appsettings.json`` file under ``./backend/src``, and the frontend is configured as in development.
Check this [here](##Configuration).

### Docker
For configuration of the created docker images, the two dockerfiles can be configured, but this is not nessesary.
The creation and start of the containers are configured with the ``docker-compose.yml`` file at root level.
With the current configuration the frontend will be served as a container at port 3013, and the backend will be served at port 3014.


## Build release versions
### Backend
To deploy the backend, we compile the project for production. This is done in two simple steps with the commands below. (Assumes the current directory is `backend/src/` )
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

When this is done, the application should ba available. The frontend at [http://localhost:3013](http://localhost:3013) and the backend at [http://localhost:3014](http://localhost:3014).

# Populating the application with data
To test the application, there were created a python script for populating the database with some metadata.

TODO: Ask Emanuele 
