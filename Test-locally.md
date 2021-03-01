## Build client package

In directory _shopping-list/client_

`npm install`
`npm run build`

## Start dboo

From command prompt (doesn't matter where from):

`dbood -d`

## Install dboo and other node modules

In directory _shopping-list/server_

`npm install`

## Create database

`
node ./script/create_database.js
node ./script/define_types.js
`



## Run server

In directory _shopping-list/server_

`node server.js`