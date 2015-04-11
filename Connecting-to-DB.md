[Back to Overview](https://github.com/biggora/caminte/wiki)
### Connecting to DB

* [MySQL/MariaDB](https://github.com/biggora/caminte/wiki/Connecting-to-DB#mysql)
* [SQlite 3](https://github.com/biggora/caminte/wiki/Connecting-to-DB#sqlite)
* [PostgreSQL](https://github.com/biggora/caminte/wiki/Connecting-to-DB#postgres)
* [Redis](https://github.com/biggora/caminte/wiki/Connecting-to-DB#redis)

First, we need to define a connection.
<a name="mysql"></a>
#### MySQL

For MySQL database need install [mysql client](https://github.com/felixge/node-mysql/). Then:

    $ npm install mysql --save

```javascript
    var caminte = require('caminte'),
    Schema = caminte.Schema,
    db = {
         driver     : "mysql", // mariadb
         host       : "localhost",
         port       : "3306",
         username   : "test",
         password   : "test",
         database   : "test"
         pool       : true // optional for use pool directly 
    };

    var schema = new Schema(db.driver, db);
```
<a name="sqlite"></a>
#### SQLite

For SQLite database need install [sqlite3 client](https://github.com/developmentseed/node-sqlite3/). Then:

    $ npm install sqlite3 --save

```javascript
    var caminte = require('caminte'),
    Schema = caminte.Schema,
    db = {
         driver     : "sqlite3",
         database   : "/db/mySite.db"
    };

    var schema = new Schema(db.driver, db);
```

<a name="postgres"></a>
#### PostgreSQL

For PostgreSQL database need install [postgres client](https://github.com/brianc/node-postgres/). Then:

    $ npm install pg --save

```javascript
    var caminte = require('caminte'),
    Schema = caminte.Schema,
    db = {
         driver     : "postgres",
         host       : "localhost",
         port       : "5432",
         username   : "test",
         password   : "test",
         database   : "test"
         pool       : true // optional for use pool directly 
    };

    var schema = new Schema(db.driver, db);
```

<a name="redis"></a>
#### Redis

For Redis database need install [redis client](https://github.com/mranney/node_redis/). Then:

    $ npm install redis --save

```javascript
    var caminte = require('caminte'),
    Schema = caminte.Schema,
    db = {
         driver     : "redis",
         host       : "localhost",
         port       : "6379"
    };

    var schema = new Schema(db.driver, db);
```
