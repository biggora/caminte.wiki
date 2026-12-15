[Back to Overview](https://github.com/biggora/caminte/wiki)

_This page describes the source in the repository. In the release on npm (0.4.1) an `or` was not a real OR on the SQL adapters, an unknown operator was ignored, and `where` given one object ignored it._

Rows and documents are read and written through the static methods of a
model. Every method that takes conditions runs in one of two ways:

- with a callback: it runs at once, and answers to the callback;
- without a callback and without a condition: it answers a `Query`, the
  query builder, which chains conditions and runs when told to.

```javascript
// with a callback
Post.find({ where: { published: true }, order: 'created DESC' }, function (err, posts) {
   // your code here
});

// the builder
var Query = Post.find();
Query.where('published', true).desc('created');
Query.run({}, function (err, posts) {
   // your code here
});
// the same, awaited: `await` runs the builder
const posts = await Post.find().where('published', true).desc('created');
```

`all()`, `find()`, `findOne()` and `remove()` answer the builder when
they get no argument (for `all`, `find` and `findOne`: no callback and no
`where`). Given a condition and no callback, the first three answer a
promise, which runs the query at once and has no `order`, `limit` or
`where` on it:

```javascript
// TypeError: User.find(...).order is not a function
User.find({ where: { active: true } }).order('created DESC');

// the order in the object
User.find({ where: { active: true }, order: 'created DESC' }, callback);
```

### Query Interface API
* [where](#where)
* [gt](#gt)
* [gte](#gte)
* [lt](#lt)
* [lte](#lte)
* [ne, neq](#ne)
* [in, inq](#in)
* [nin](#nin)
* [regex](#regex)
* [like](#like)
* [nlike](#nlike)
* [between](#between)
* [or](#or)
* [sort, order](#sort)
* [group](#group)
* [asc](#asc)
* [desc](#desc)
* [limit](#limit)
* [skip](#skip)
* [slice](#slice)
* [Running the query](#running)

<a name="queries"></a>
#### The operators in a `where`

| Operator | Meaning | Example |
|----------|---------|---------|
| `gt`, `gte` | greater than, or equal | `{ age: { gt: 18 } }` |
| `lt`, `lte` | less than, or equal | `{ age: { lt: 65 } }` |
| `ne`, `neq` | not equal | `{ status: { ne: 'deleted' } }` |
| `in`, `inq` | one of | `{ role: { in: ['admin'] } }` |
| `nin` | none of | `{ role: { nin: ['banned'] } }` |
| `like`, `nlike` | a pattern with `%` and `_` (a case-insensitive regular expression on Neo4j) | `{ name: { like: '%john%' } }` |
| `regex` | a regular expression, `/pattern/flags` or a `RegExp` | `{ name: { regex: '/^a/i' } }` |
| `between` | from, to | `{ age: { between: [18, 65] } }` |
| `or` | a list of conditions of which at least one has to hold | `{ or: [{ age: { lt: 18 } }, { age: { gt: 65 } }] }` |

The keys of a `where` are combined with AND. An empty `or` matches
nothing. `or` is supported by sqlite3, mysql, mariadb, postgres,
firebird, cassandra, memory, nano (couchdb), arango, neo4j, couchbase,
mongo, mongoose and tingodb; not by redis, rethinkdb and riak.

An unknown operator is refused with `Unsupported where operator "..."` by
the SQL adapters, cassandra, arango, neo4j and couchbase. A column named
in `where`, `order` or `fields` must be a plain identifier or a property
of the model.

<a name="where"></a>
#### #where(key, val), #where(conditions)

One condition, or every condition of one object. A key alone is kept for
the operator that follows.

```javascript
var Query = User.find();
Query.where('userId', user.id);
Query.run({}, function(err, users){
   // your code here
});
// the same as prev
User.find({where: {userId: user.id}}, function(err, users){
   // your code here
});

// several conditions at once
User.find().where({ role: 'admin', active: true }).all(function (err, users) {
   // your code here
});
```

<a name="gt"></a>
#### #gt(key, val)

Greater than. The short form needs the key first: `where('userId')`
remembers it for the operator that follows.

```javascript
Query.gt('userId', 100);
Query.where('userId').gt(100);
// the same as prev
User.find({
      where: {
         userId: {
              gt : 100
         }
      }
    }}, function(err, users){
   // your code here
});
```

<a name="gte"></a>
#### #gte(key, val)

Greater than or equal.

```javascript
Query.gte('userId', 100);
Query.where('userId').gte(100);
```

<a name="lt"></a>
#### #lt(key, val)

Less than.

```javascript
Query.lt('visits', 100);
Query.where('visits').lt(100);
```

<a name="lte"></a>
#### #lte(key, val)

Less than or equal.

```javascript
Query.lte('visits', 100);
Query.where('visits').lte(100);
```

<a name="ne"></a>
#### #ne(key, val), #neq(key, val)

Not equal.

```javascript
Query.ne('userId', 100);
Query.where('userId').neq(100);
```

<a name="in"></a>
#### #in(key, val), #inq(key, val)

One of the values.

```javascript
Query.in('userId', [1,5,7,9]);
Query.where('userId').inq([1,5,7,9]);
```

<a name="nin"></a>
#### #nin(key, val)

None of the values.

```javascript
Query.nin('id', [1,2,3]);
```

<a name="regex"></a>
#### #regex(key, val)

A regular expression.

```javascript
Query.regex('title', 'intel');
Query.where('title').regex('intel');
```

<a name="like"></a>
#### #like(key, val)

A pattern with `%` and `_`.

```javascript
Query.like('title', '%intel%');
```

<a name="nlike"></a>
#### #nlike(key, val)

Not the pattern.

```javascript
Query.nlike('title', '%intel%');
```

<a name="between"></a>
#### #between(key, val)

From, to.

```javascript
Query.between('created', ['2013-01-01','2013-01-08']);
```

<a name="or"></a>
#### #or(values)

A list of conditions of which at least one has to hold.

```javascript
Query.or([{ age: { lt: 18 } }, { age: { gt: 65 } }]);
```

<a name="sort"></a>
#### #sort(key, val), #order(key, val)

The column and the direction. `-column` alone means descending.

```javascript
Query.sort('title DESC');
Query.sort('title', 'DESC');
Query.order('-title');
// the same as prev
Post.find({
      order: 'title DESC'
    }}, function(err, posts){
   // your code here
});
```

<a name="group"></a>
#### #group(key)

Group by a column. The SQL adapters only.

```javascript
Query.group('title');
```

<a name="asc"></a>
#### #asc(key)

Ascending order.

```javascript
Query.asc('title');
// the same as
Query.sort('title ASC');
```

<a name="desc"></a>
#### #desc(key)

Descending order.

```javascript
Query.desc('title');
// the same as
Query.sort('title DESC');
```

<a name="skip"></a>
#### #skip(val)

Where to begin.

```javascript
Query.skip(10);
// the same as prev
Post.find({
      skip: 10
    }}, function(err, posts){
   // your code here
});
```

<a name="limit"></a>
#### #limit(val)

How many rows at the most.

```javascript
Query.limit(10);
```

<a name="slice"></a>
#### #slice([skip, limit])

Both at once.

```javascript
Query.slice([20,10]);
// the same as prev
Post.find({
      skip: 20,
      limit: 10
    }}, function(err, posts){
   // your code here
});
```

<a name="running"></a>
#### Running the query

- `all(params, callback)`, `run` and `exec`: the records; `params` adds to what the chain built
- `find(params, callback)`: the same
- `findOne(params, callback)`: one record, or `null`
- `remove(params, callback)`: deletes the records that match
- `await` runs `all` (the builder is thenable)
