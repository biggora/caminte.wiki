[Back to Overview](https://github.com/biggora/caminte/wiki)

#### Common API methods

* [create](https://github.com/biggora/caminte/wiki/Common-API-methods#createcallback)
* [all, run](https://github.com/biggora/caminte/wiki/Common-API-methods#allparams-callback)
* [find](https://github.com/biggora/caminte/wiki/Common-API-methods#findparams-callback)
* [findOrCreate](https://github.com/biggora/caminte/wiki/Common-API-methods#findorcreateparams-data-callback)
* [findOne](https://github.com/biggora/caminte/wiki/Common-API-methods#findoneparams-callback)
* [findById](https://github.com/biggora/caminte/wiki/Common-API-methods#findbyidid-callback)
* [update](https://github.com/biggora/caminte/wiki/Common-API-methods#updateparams-data-callback)
* [updateOrCreate, upsert](https://github.com/biggora/caminte/wiki/Common-API-methods#updateorcreateparams-data-callback)
* [count](https://github.com/biggora/caminte/wiki/Common-API-methods#countparams-callback)
* [remove](https://github.com/biggora/caminte/wiki/Common-API-methods#removeparams-callback)
* [destroy](https://github.com/biggora/caminte/wiki/Common-API-methods#destroycallback)
* [destroyAll](https://github.com/biggora/caminte/wiki/Common-API-methods#destroyallcallback)

#### Just instantiate model

```javascript
   var post = new Post();
```

<a name="create"></a>
#### #create(callback)

Save model (of course async)

```javascript
Post.create(function(err){
   // your code here
});
// same as new Post({userId: user.id});
user.posts.build
// same as Post.create({userId: user.id}, function(err){
   // your code here
// });
// use promise
Post.create({userId: user.id}).then(function(created){
   // your code here
});
user.posts.create(function(err){
   // your code here
});
```

<a name="all"></a>
#### #all(params, callback)

Get all instances

```javascript
// all published posts
var Query = Post.all();
Query.where('published', true).desc('date');
Query.run({}, function(err, post){
   // your code here
});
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
})
// use promise
Post.all({where:{userId: 2}, order: 'id', limit: 10, skip: 20}).then(function (founds) {
   // your code here
});
```

<a name="find"></a>
#### #find(params, callback)

Find instances

```javascript
// all posts
Post.find(function(err, posts){
   // your code here
});

// all posts by user
var Query = Post.find();
Query.where('userId', 2);
Query.order('id', 'ASC');
Query.skip(20).limit(10);

Query.run({},function(err, posts){
   // your code here
});

// the same as prev
Post.find({where: {userId: user.id}, order: 'id', limit: 10, skip: 20}, function(err, posts){
   // your code here
});
```

<a name="findorcreate"></a>
#### #findOrCreate(params, data, callback)

Find if exists or create instance.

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
#### #findOne(params, callback)

Get one latest instance
{where: {published: true}, order: 'date DESC'}
```javascript
Post.findOne({where: {published: true}, order: 'date DESC'}, function(err, post){
   // your code here
});
// or
var Query = Post.findOne();
Query.where('published',true).desc('date');
Query.run({}, function(err, post){
   // your code here
});
```

<a name="findbyid"></a>
#### #findById(id, callback)

Find instance by id

```javascript
User.findById(1, function(err, user){
   // your code here
})
```

<a name="upsert"></a>
#### #updateOrCreate(params, data, callback)

Update if exists or create instance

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
#### #update(params, data, callback)

Update if exists instance

```javascript
User.update({
      where : {
           email: 'example@example.com'
        }
    }, {
      active: 0
    }, function(err, user){
      // your code here
});
// or
 Post.update({
       id: {
          inq: [100, 101, 102]
       }
     }, {
       tag: 'city'
     }, function(err, post){
       // your code here
 });
```

<a name="count"></a>
#### #count(params, callback)

Count instances

```javascript
// count posts by user
Post.count({where: {userId: user.id}}, function(err, count){
   // your code here
});
```

<a name="remove"></a>
#### #remove(params, callback)

Remove instances.

```javascript
// remove all unpublished posts
Post.remove({where: {published: false}},function(err){
   // your code here
});
```

<a name="destroy"></a>
#### #destroy(callback)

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

<a name="destroyall"></a>
#### #destroyAll(callback)

Destroy all instances

```javascript
User.destroyAll(function(err){
   // your code here
});
```
<a name="scope"></a>
### Define scope

```javascript
Post.scope('active', { published : true });

Post.active(function(err, posts){
    // your code here
});

```

<a name="custom"></a>
### Define any Custom Method

```javascript
User.prototype.getNameAndAge = function () {
    return this.name + ', ' + this.age;
};
```