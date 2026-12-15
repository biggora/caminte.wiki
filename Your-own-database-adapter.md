[Back to Overview](https://github.com/biggora/caminte/wiki)

_This page describes the source in the repository._

<a name="adapter"></a>

### Your own database adapter

The first argument of the `Schema` constructor names the adapter. It is
one of:

- the name of a built-in one (`'mysql'`, `'redis'`, ...);
- a package `caminte-<name>`, installed in the project:

```javascript
var schema = new Schema('couch-db-adapter', { host: '127.0.0.1', port: 5984 });
// looks for the package caminte-couch-db-adapter
```

- the absolute path of a module (a name that starts with `/`);
- the adapter module itself, as an object:

```javascript
var myAdapter = require('./my-adapter');
var schema = new Schema(myAdapter, { host: '127.0.0.1' });
```

### What the module has to have

It exports `initialize`, which gets the schema and a callback, and puts
the adapter on the schema:

```javascript
exports.initialize = function (schema, callback) {
    schema.client = new Driver(schema.settings);   // yours to keep
    schema.adapter = new MyAdapter(schema.client);
    callback();          // or callback(err) when the connection failed
};
```

The callback may come later, when the driver is connected: the methods
of a model wait for the `connected` event of the schema, which
`initialize`'s caller emits after the callback. A failed connection is
reported through it, and every call that waited is rejected.

The adapter itself has these methods, each with the callback as its last
argument and returning a promise:

| Method | Answers |
|--------|---------|
| `define({ model, properties, settings })` | registers a model |
| `create(model, data, callback)` | `callback(err, id, rev)` |
| `save(model, data, callback)` | updates the record `data.id` |
| `updateAttributes(model, id, data, callback)` | the same, with the id apart |
| `findById(model, id, callback)` | `callback(err, record)` |
| `all(model, filter, callback)` | `callback(err, records)`; `filter` has `where`, `order`, `limit`, `skip`, `fields` |
| `count(model, callback, filter)` | `callback(err, n)` |
| `exists(model, id, callback)` | `callback(err, boolean)` |
| `destroy(model, id, callback)` | deletes the record |
| `destroyAll(model, callback)` | deletes every record of the model |
| `remove(model, filter, callback)` | deletes the records that match |

And, when the database can do it:

| Method | For |
|--------|-----|
| `update(model, filter, data, [options], callback)` | `Model.update()`, which answers `{ affected: n }` |
| `updateOrCreate(model, data, callback)` | one call instead of a find and a save |
| `query(sql, values, callback)` | `Model.query()`, a raw statement |
| `ensureIndex(model, fields, params, callback)` | `Model.ensureIndex()` |
| `automigrate(callback)`, `autoupdate(callback)`, `isActual(callback)` | the schema methods of the same names |
| `begin`, `commit`, `rollback(params, callback)` | transactions (MySQL and MariaDB only, today) |
| `disconnect(callback)` | `schema.disconnect()` |
| `defineForeignKey(className, key, callback)` | `callback(err, keyType)` |
| `freezeSchema()` | called before `automigrate`, `autoupdate` and `isActual` |

`Model.query()`, `Model.update()`, `Model.ensureIndex()` and the transactions
answer with an `AdapterError` (`Model::query not defined for this adapter`,
...) when the adapter has none of them; a method of the first table that is
missing is a `TypeError` on its first call, so an adapter has all of them.

### The rules of a query

- A value is a bound parameter, never part of the text of a statement.
- A name that comes from a query (`where`, `order`, `fields`) is checked
  with `utils.isColumnName(name, properties)` and refused when it is
  neither a plain identifier nor a property of the model.
- An operator that is not one of `gt`, `gte`, `lt`, `lte`, `ne`, `neq`,
  `like`, `nlike`, `regex`, `between`, `in`, `inq`, `nin` is refused
  with `Unsupported where operator "<name>"`.

The adapters of the repository (`lib/adapters/`) are the examples; the
memory adapter (`lib/adapters/memory.js`) is the smallest complete one.
