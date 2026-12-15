[Back to Overview](https://github.com/biggora/caminte/wiki)

_This page describes the source in the repository. The release on npm (0.4.1) takes other drivers and another name for the user: see [the migration guide](https://github.com/biggora/caminte/blob/master/MIGRATION.md)._

### Connecting to DB

* [Config parameters](#config-parameters)
  * [MySQL/MariaDB](#mysql)
  * [SQLite 3](#sqlite)
  * [PostgreSQL](#postgres)
  * [Redis](#redis)
  * [MongoDB](#mongo)
  * [The other adapters](#others)

CaminteJS has no driver of its own: install the one of your database in
your project. The connection is made in the background; the methods of a
model wait for it.

```javascript
var caminte = require('caminte');
var Schema = caminte.Schema;
var schema = new Schema('redis', { host: '127.0.0.1', port: 6379 });

var Post = schema.define('Post', { title: { type: schema.String, limit: 255 } });

Post.all(function (err, posts) { ... });   // waits for the connection
```

The names of the adapters: `memory`, `redis`, `sqlite3` (`sqlite`),
`mysql` (`mariadb`, `mysqldb`), `postgres`, `firebird`, `mongodb`
(`mongo`), `mongoose`, `tingodb`, `nano` (`couchdb`, `couch`), `neo4j`,
`arango`, `cassandra`, `couchbase`, `rethinkdb` (`rethink`), `riak`,
`http`. A driver that is not installed makes `new Schema(...)` throw.

#### Config parameters

What every adapter reads; what is specific to one is under its own
heading below.

- _string_ __host__: the server host; `'localhost'` or `'127.0.0.1'` by default
- _number_ __port__: the server port; the default port of the database
- _string_ __username__: the database user (the old name `user` is not read)
- _string_ __password__: the user's password
- _string_ __database__: the database, the keyspace, the file, or the bucket
- _string_ __url__: a connection string, on the adapters marked below; host, port, database, user and password are read from it
- _boolean_ __pool__: a pool of connections (MySQL), a size of the pool (Firebird)
- _boolean_ __ssl__: an SSL connection (PostgreSQL, CouchDB, Couchbase)

<a name="mysql"></a>
#### MySQL/MariaDB

The driver is `mysql2` (not the `mysql` of the release on npm):

    $ npm install mysql2 --save

```javascript
var caminte = require('caminte'),
    Schema = caminte.Schema,
    config = {
         host     : "127.0.0.1",
         port     : 3306,
         username : "test",
         password : "test",
         database : "test",
         pool     : true,          // optional: a pool of connections
         connectionLimit: 10
    };

var schema = new Schema('mysql', config);
```

The database is created when it is missing. The settings of the driver
itself (`charset`, `timezone`, ...) are not read by the adapter.
`autoReconnect` (off by default) sends a `SELECT 1+1` every
`acquireTimeout` milliseconds (10000). MariaDB is the same adapter:
`new Schema('mariadb', config)`. This is the only adapter with
transactions: `schema.begin()`, `schema.commit()`, `schema.rollback()`.

<a name="sqlite"></a>
#### SQLite 3

    $ npm install sqlite3 --save

```javascript
var caminte = require('caminte'),
    Schema = caminte.Schema,
    config = {
         driver     : "sqlite3",
         database   : "/db/mySite.db"     // or ':memory:'
    };

var schema = new Schema(config.driver, config);
```

With `':memory:'` the tables are created when the adapter connects:
define the models right after the schema.

<a name="postgres"></a>
#### PostgreSQL

The driver is `pg`:

    $ npm install pg --save

```javascript
var caminte = require('caminte'),
    Schema = caminte.Schema,
    config = {
         driver     : "postgres",
         host       : "127.0.0.1",
         port       : 5432,
         username   : "test",
         password   : "test",
         database   : "test",
         ssl        : false
    };

var schema = new Schema(config.driver, config);
```

One `pg.Client` serves the whole schema: there is no connection pool. A
missing database is created when the schema has a valid `username`.

<a name="redis"></a>
#### Redis

The adapter is written for redis v4 and later:

    $ npm install redis --save

```javascript
var caminte = require('caminte'),
    Schema = caminte.Schema,
    config = {
         driver     : "redis",
         host       : "127.0.0.1",
         port       : 6379,
         database   : 0
    };

var schema = new Schema(config.driver, config);
```

`options` are merged into the options of `redis.createClient()`. The
keys of a `where` are combined with AND; there is no `or`.

<a name="mongo"></a>
#### MongoDB

    $ npm install mongodb --save

```javascript
var config = {
    driver: 'mongodb',
    url: 'mongodb://user:password@127.0.0.1:27017/myapp'
};
var schema = new Schema(config.driver, config);
```

Or with `host`, `port`, `database`, `username` and `password`. A model
is the collection of its own name, or the one its settings name
(`collection`).

<a name="others"></a>
#### The other adapters

Firebird, MongoDB through Mongoose, TingoDB, CouchDB (`nano`), Neo4j,
ArangoDB (`arango`), Cassandra, Couchbase, RethinkDB, Riak: their
settings are in the
[configuration reference](https://github.com/biggora/caminte/blob/master/docs/configuration.md),
and what each of them can do in the
[adapter guide](https://github.com/biggora/caminte/blob/master/docs/adapters.md).
