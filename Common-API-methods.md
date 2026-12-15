[Back to Overview](https://github.com/biggora/caminte/wiki)

_This page describes the source in the repository. Every method takes a callback and returns a promise without one._

<a name="api"></a>
#### Common API methods

* [create](#create)
* [all, run](#all)
* [find](#find)
* [findOrCreate](#findorcreate)
* [findOne](#findone)
* [findById](#findbyid)
* [update](#update)
* [updateOrCreate, upsert](#upsert)
* [count](#count)
* [remove](#remove)
* [destroy](#destroy)
* [destroyAll](#destroyall)
* [Scope](#scope)
* [Define any Custom Method](#custom)

The same call with a promise:

```javascript
Post.create({ title: 'Hello' }).then(function (created) {
   // your code here
});
// or with async / await
const created = await Post.create({ title: 'Hello' });
```

#### Just instantiate model

```javascript
   var post = new Post();
```

<a name="create"></a>
#### #create(data, [callback])

Save a new model.

```javascript
Post.create(function(err){
   // your code here
});
// with data
Post.create({title: 'Hello'}, function(err, post){
   // your code here
});
// through the scope of a hasMany: a Post with the userId of the user
user.posts.create({title: 'Hello'}, function(err, post){
   // your code here
});
```

`create` validates the data first and answers a `ValidationError` for an
invalid record. It runs the `beforeCreate` and `afterCreate` hooks.

<a name="all"></a>
#### #all([params], [callback])

Get the instances.

```javascript
// all posts
Post.all(function(err, posts){
   // your code here
});
// all posts by user
Post.all({where: {userId: 2}, order: 'id', limit: 10, skip: 20}, function(err, posts){
   // your code here
});
// the same as prev
user.posts(function(err, posts){
   // your code here
});
```

With no callback and no condition, `all` answers the [query builder](https://github.com/biggora/caminte/wiki/Query-Interface#queries),
which `await` runs:

```javascript
const posts = await Post.all({where: {userId: 2}, order: 'id', limit: 10, skip: 20});
```

`params`: `where`, `order`, `limit`, `skip` (`offset`), `fields`, `group`.

<a name="find"></a>
#### #find([params], [callback])

The same method as `all`.

```javascript
// all posts by user
Post.find({where: {userId: 2}, order: 'id', limit: 10, skip: 20}, function(err, posts){
   // your code here
});

// the query builder
var Query = Post.find();
Query.where('userId', 2);
Query.order('id', 'ASC');
Query.skip(20).limit(10);
Query.run({}, function(err, posts){
   // your code here
});
```

<a name="findorcreate"></a>
#### #findOrCreate(query, data, [callback])

Answer the record the query finds, or create one from the query and the data.

```javascript
// find user by email
User.findOrCreate({
      email : 'example@example.com'
    }, {
      name : 'Gocha',
      age : 31
    }, function(err, user){
      // your code here
});
```

<a name="findone"></a>
#### #findOne([params], [callback])

Get one instance; `null` when nothing matches.

```javascript
Post.findOne({where: {published: true}, order: 'created DESC'}, function(err, post){
   // your code here
});
// the same as prev
var Query = Post.findOne();
Query.where('published', true).desc('created');
Query.run({}, function(err, post){
   // your code here
});
```

<a name="findbyid"></a>
#### #findById(id, [callback])

Find instance by id; `null` when there is none.

```javascript
User.findById(1, function(err, user){
   // your code here
})
```

<a name="upsert"></a>
#### #updateOrCreate(query, data, [callback])

Update if the query finds a record, or create one from the query and the data. `upsert` is another name of it.

```javascript
Post.updateOrCreate({
      id: 100
    }, {
      title: 'Riga',
      tag: 'city'
    }, function(err, post){
      // your code here
});
// or
User.updateOrCreate({
      email: 'example@example.com'
    }, {
      name: 'Alex',
      age: 43
    }, function(err, user){
      // your code here
});
```

<a name="update"></a>
#### #update(filter, data, [callback])

Update the records the filter matches; answers `{ affected: n }`. Not on memory, http and riak.

```javascript
User.update({
      where : {
           email: 'example@example.com'
        }
    }, {
      active: 0
    }, function(err, result){
      // your code here
});
// or
 Post.update({
       id: {
          inq: [100, 101, 102]
       }
     }, {
       tag: 'city'
     }, function(err, result){
       // your code here
 });
```

<a name="count"></a>
#### #count([params], [callback])

Count instances. The condition can be given as it is, or inside a `where`.

```javascript
// count posts by user
Post.count({where: {userId: user.id}}, function(err, count){
   // your code here
});
Post.count({userId: user.id}, function(err, count){
   // your code here
});
// all of them
Post.count(function(err, count){
   // your code here
});
```

<a name="remove"></a>
#### #remove(params, [callback])

Remove the instances that match.

```javascript
// remove all unpublished posts
Post.remove({where: {published: false}}, function(err){
   // your code here
});
Post.remove({published: false}, function(err){
   // your code here
});
```

<a name="destroy"></a>
#### #destroy([callback])

Destroy instance

```javascript
User.findById(22, function(err, user) {
    user.destroy(function(err){
       // your code here
    });
});
// or
User.destroyById(22, function(err) {
    // your code here
});
```

`destroyById` answers a `NotFoundError` when there is no record with that id.

<a name="destroyall"></a>
#### #destroyAll([callback])

Destroy every instance of the model. It takes no condition: to remove
the records of a condition, `remove` is the method.

```javascript
User.destroyAll(function(err){
   // your code here
});
```

<a name="scope"></a>
#### Scope

```javascript
Post.scope('active', { published : true });

Post.active(function(err, posts){
    // your code here
});
// with a condition of its own, added to the one of the scope
Post.active({ where: { title: 'Hello' } }, function(err, posts){
    // your code here
});
```

A scope reads the database on every call. A `hasMany` relation makes a
scope on the instance: `user.posts`.

<a name="custom"></a>
#### Define any Custom Method

```javascript
User.prototype.getNameAndAge = function () {
    return this.name + ', ' + this.age;
};
```
