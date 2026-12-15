[Back to Overview](https://github.com/biggora/caminte/wiki)

_This page describes the source in the repository._

#### Define Model

Models are defined through the `Schema` interface:

```javascript
// define models
var Post = schema.define('Post', {
    title:     { type: schema.String,  limit: 255 },
    content:   { type: schema.Text },
    params:    { type: schema.JSON },
    date:      { type: schema.Date,    default: Date.now },
    published: { type: schema.Boolean, default: false, index: true }
});

// simplier way to describe model
var User = schema.define('User', {
    name:         String,
    bio:          schema.Text,
    approved:     Boolean,
    joinedAt:     Date,
    age:          Number
});
```

A property takes:

- `type`: one of the [types](https://github.com/biggora/caminte/wiki/Schema-data-types#types)
- `default`: a value, or a function that makes one
- `index`: a named index on the column
- `unique`: a named `UNIQUE` index on the column
- `limit`: the length of a string column, or of an integer one
- `allowNull`: `false` makes a `NOT NULL` column (sqlite3, MySQL, MariaDB, PostgreSQL, Firebird)

A model gets an `id` by default: an integer the database makes. A model
can bring its own `id` column instead: it declares `id` and names it a
primary key.

The settings of a model (the third argument): `primaryKeys`, `indexes`,
and `table` (or `collection` on MongoDB) for a name other than the one of
the model.

Create CaminteJS Models in few minutes with [online model creator](http://www.camintejs.com/en/creator).

#### Define Indices

```js
// Add single-column index
var User = schema.define('User', {
    email:     { type: schema.String, allowNull: false, unique: true },
    name:      { type: schema.String, allowNull: false, limit: 255, index: true },
    content:   { type: schema.Text },
    params:    { type: schema.JSON },
    date:      { type: schema.Date,   default: Date.now }
});

// Add multi-column index
var User = schema.define('User', {
    email:          { type: schema.String, allowNull: false },
    name:           { type: schema.String, allowNull: false },
    birthDate:      { type: schema.Date },
    pendingPeriod:  { type: schema.Number, default: 0 },
    createdByAdmin: { type: schema.Boolean, default: 1 }
}, {
    indexes: {
        idx_1: {
            columns: 'email, createdByAdmin'
        },
        idx_2: {
            columns: 'name'
        }
    }
});
```

A unique property is one named `UNIQUE` index on every SQL adapter. The
tables are made by `schema.autoupdate()`.

#### Define Primary Keys

```js
// the key caminte makes: an integer `id`
var Student = schema.define("Student", {
    name: { type: schema.String }
}, {
    primaryKeys: ["id"]
});

// a key the model brings: `id` is declared, and named a primary key
var Token = schema.define("Token", {
    id:   { type: schema.String, limit: 36 },
    name: { type: schema.String }
}, {
    primaryKeys: ["id"]
});
```

With a declared `id`, the record brings its id, or the `default` of the
property makes it. `primaryKeys` can name other columns as well:
`primaryKeys: ["stuID", "school"]`.

#### Accessing a Model

```js
// models also accessible in schema, under the name they were defined with:
schema.models.User;
schema.models.Post;
schema.modelNames();     // ['User', 'Post']
schema.model('User');
```

`caminte.model(name)` looks for the name in lower case: it finds a model
that was defined with a lower-case name (`schema.define('user', ...)`),
the way the models of caminte-cli are.
