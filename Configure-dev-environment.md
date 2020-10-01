### Database
We will utilize `Timescaledb` as timeseries database, and `PostgreSQL` as relational database.

The database can be run locally. We have chosen to use docker for this.
To create this database with docker you can run the command
`` sudo docker run -d --name timescaledb-customerDriven -p 5432:5432 -e POSTGRES_PASSWORD=password timescale/timescaledb:latest-pg12 ``
With this, the database runs locally at port 5432, with password `password`.

There is also a database running at `http://sanderkk.com:5432`, using the same password.  
`connection-string: "Host=sanderkk.com;Username=postgres;Password=password;Database=fishfarm"`

(This will change once we deploy to azure)

### Backend
The backend is developed in C# and .Net core, and thus needs the `dotnet-core SDK 3.1` for running.
The solutions and tests are written with .Net core, and this is all you should need for the functions

Download .Net core from microsoft, at:
https://dotnet.microsoft.com/download/dotnet-core/3.1

To run the backend locally, you need to follow a few steps.

#### Running backend API
Go to the `/backend/src` directory
- First restore the nuget packages
`` dotnet restore ``
- Then you can run the backend with the command
`` dotnet run watch ``
The api is now running at port 5000.
Access to playground for testing out a query is on domain:5000/playground.

#### Running tests
Go to `/backend` where the sln file is located.
- First restore the nuget packages
`` dotnet restore ``
- Then you can run the tests with the command
`` dotnet test ``

### Frontend
The frontend is created with node and react.
You therefore need `node` installed.
We develop using the current lts version.

#### To run the frontend in a dev server
Go to the `/frontend/src` directory
- First install all dependencies with the command `npm i`
- Then you can start the server with the command `npm start`
The web server is now running at port 3000

#### React tests 
Go to the `/frontend/src` directory
- First install all dependencies with the command `npm i`
- Then you can start the tests with the command `npm test`

### End-to-end tests
End-to-end tests are based on node.
These can be run with from the `/frontend/tests` directory.  
Use the command `npm run ci` to run the tests in the terminal or  
use the command `npm run interactive` to run the tests in an interactive runner. 

For the end-to-end tests to run, specific webdriver for different browsers are needed. Currently, the driver for chrome is currently located in the `/frontend/tests` directory.

(Remember to install node packages locally first. This can be done with the command `npm install`)