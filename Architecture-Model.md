The application is divided into three components, [[DB]], [[backend]], [[frontend]].

# Technologies

## Database

The database uses a rdbms. The objective is for the application to be independent of any specific db system, but the default implementation for now will use MariaDB.

The database is the persistent storage for all business data, with one table for each business class. It also has separate tables containing information that don't directly correspond to business objects, such as the version of the database schema.

The db infrastructure must be provided (e.g. MariaDB preinstalled). The schema itself will be initialised by the backend on first launch (or updated when a new backend version requires a schema change).

## Backend

The default backend is developed in Python. For mariaDB, it uses the mysql library to establish a connection to the database.

For the moment, the backend also serves the frontend to users.

The backend connects to the database and handles data extraction. It provides endpoints to the frontend to retrieve data as needed.

It also receives any new or changed data from the frontend system, persists it in the database and notifies other sessions as needed (whether these sessions belong to the same user or not). The connection to the frontend instances runs via websocket.

It administers user sessions and authenticates users. It also executes any schema changes on the database.

## Frontend

The frontend is an Angular single page application, for the moment served by the backend server. It connects to the backend via WebSocket.