[Back to Overview](https://github.com/biggora/caminte/wiki)
### Connecting to DB

* [Config parameters](https://github.com/biggora/caminte/wiki/Connecting-to-DB#config-parameters)
  * [Example connection](https://github.com/biggora/caminte/wiki/Connecting-to-DB#mysql)
    * [MySQL/MariaDB](https://github.com/biggora/caminte/wiki/Connecting-to-DB#mysql)
    * [SQlite 3](https://github.com/biggora/caminte/wiki/Connecting-to-DB#sqlite)
    * [PostgreSQL](https://github.com/biggora/caminte/wiki/Connecting-to-DB#postgres)
    * [Redis](https://github.com/biggora/caminte/wiki/Connecting-to-DB#redis)

#### Config parameters

- _object_ __config__: can contain any of the following optional properties
  - _string_ __driver__:
     - default value: `null`
     - adapter to use when connecting to database server
  - _string_ __user__:
     - default value: `process.env.USER`
     - Database user
  - _string_ __database__:
     - default value: `process.env.USER`
     - database to use when connecting to database server
  - _string_ __password__:
     - default value: `null`
     - user's password for database server
  - _number_ __port__:
     - default value: `depends by adapter`
     - port to use when connecting to database server
  - _string_ __host__:
     - default value: `null`
     - host address of database server
     - used to initialize underlying net.Stream()
  - _bool_ __pool__:
     - default value: `false`
     - used pooling connections to connect to server
  - _bool_ __ssl__:
     - default value: `false`
     - whether to try SSL/TLS to connect to server


First, we need to define a connection.

<a name="mysql"></a>
#### MySQL/MariaDB

For MySQL database need install [mysql client](https://github.com/felixge/node-mysql/). Then:

    $ npm install mysql --save

```javascript
    var caminte = require('caminte'),
    Schema = caminte.Schema,
    config = {
         driver     : "mysql", // mariadb
         host       : "localhost",
         port       : "3306",
         username   : "test",
         password   : "test",
         database   : "test",
         pool       : true // optional for use pool directly 
    };

    var schema = new Schema(config.driver, config);
```
<a name="sqlite"></a>
#### SQLite 3

For SQLite database need install [sqlite3 client](https://github.com/developmentseed/node-sqlite3/). Then:

    $ npm install sqlite3 --save

```javascript
    var caminte = require('caminte'),
    Schema = caminte.Schema,
    config = {
         driver     : "sqlite3",
         database   : "/db/mySite.db"
    };

    var schema = new Schema(config.driver, config);
```

<a name="postgres"></a>
#### PostgreSQL

For PostgreSQL database need install [postgres client](https://github.com/brianc/node-postgres/). Then:

    $ npm install pg --save

```javascript
    var caminte = require('caminte'),
    Schema = caminte.Schema,
    config = {
         driver     : "postgres",
         host       : "localhost",
         port       : "5432",
         username   : "test",
         password   : "test",
         database   : "test",
         pool       : true // optional for use pool directly 
    };

    var schema = new Schema(config.driver, config);
```

<a name="redis"></a>
#### Redis

For Redis database need install [redis client](https://github.com/mranney/node_redis/). Then:

    $ npm install redis --save

```javascript
    var caminte = require('caminte'),
    Schema = caminte.Schema,
    config = {
         driver     : "redis",
         host       : "localhost",
         port       : "6379"
    };

    var schema = new Schema(config.driver, config);
```
