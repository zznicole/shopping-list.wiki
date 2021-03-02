Steps for running the shopping-list locally. Assumes dboo server is installed in default location.

## Build client package

In directory _shopping-list/client_

`> npm install`

`> npm run build`

The npm run build must be run for every change as the server does not support auto reload of changes. 

## Create dboo server instance

From command prompt (with no arguments this will create a server instance in ~/.dboo):

`> dbood create`

## Start dboo

From command prompt (with no arguments this will start a server instance from ~/.dboo):

`> dbood -d`

## Install dboo and other node modules

In directory _shopping-list/server_

`> npm install`

To update the dboo module to the latest:

`> npm update dboo`

## Create database

The following creates the shopping-list database, access groups and user

`> node ./script/create_database.js`

The following defines the classes that the shopping-list stores in the database:

`> node ./script/define_types.js`



## Run server

In directory _shopping-list/server_

`> node server.js`

or, if above requires root permissions:

`> sudo node server.js`

An alternative to the sudo above may be to edit the shopping-list/server/config/default.json and change the httpPort to something else than 80.


