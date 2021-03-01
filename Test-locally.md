## Build client package

In directory _shopping-list/client_

`> npm install`
`> npm run build`

## Create dboo server instance

From command prompt (with no arguments this will create a server instance in ~/.dboo):

`
> dbood create
`

## Start dboo

From command prompt (with no arguments this will start a server instance from ~/.dboo):

`
> dbood -d
`

## Install dboo and other node modules

In directory _shopping-list/server_

`
> npm install
`

## Create database

`
> node ./script/create_database.js
> node ./script/define_types.js
`



## Run server

In directory _shopping-list/server_

`
> node server.js
`