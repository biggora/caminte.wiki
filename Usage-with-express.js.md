## A minimal express application

```
$ mkdir example-app
$ cd example-app
$ npm install express express-generator
$ node_modules/.bin/express . -f
$ npm install
$ ./bin/www
```

## Adding Caminte to the application
Now that we have the express application in place, we can start adding Caminte structure to it. What we need for that are the following packages: caminte, caminte-cli, sqlite3. Please note, that for the sake of simplicity this tutorial will use SQLite 3.
```
npm install --save caminte caminte-cli sqlite3
```
This will install the respective packages and uses the upcoming stable release of caminte. We can now let the caminte CLI initialize the project's directory:
```
node_modules/.bin/caminte --init
```
Running this command will create the folders config, migrations and models, like that
```
.
| 
|-- models
|   |-- User.js
|   `-- ...
|-- routes
|   |-- users.js
|   `-- ...
|-- test
|   |-- model
|   |   |-- user.js
|   |   `-- ...
|   |-- route
|   |   |-- user.js
|   |   `-- ...
|   |-- unit
|   |   |-- user.js
|   |   `-- ...
|   `-- tests.js
`-- database.js
```
## Implementing an app



