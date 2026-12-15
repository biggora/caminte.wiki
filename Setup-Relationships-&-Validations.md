[Back to Overview](https://github.com/biggora/caminte/wiki)

* [Setup Relationships](#setup-relationships)
* [Setup Validations](#setup-validations)
* [Custom Validations](#custom-validations)

_This page describes the source in the repository._

#### Setup Relationships

```javascript
User.hasMany(Post,   {as: 'posts',  foreignKey: 'userId'});
// creates a scope on the instance:
// user.posts(callback)                  the records
// user.posts.build(data)                // like new Post({userId: user.id});
// user.posts.create(data, callback)     // build and save
// user.posts.update(query, data, callback)
// user.posts.remove(query, callback)
// user.posts.destroy(id, callback)
// user.posts.destroyAll(callback)

Post.belongsTo(User, {as: 'author', foreignKey: 'userId'});
// creates instance methods:
// post.author(callback) -- getter when called with function
// post.author() -- sync getter when called without params
// post.author(user) -- setter when called with object

// work with models:
var user = new User;
user.save(function (err) {
    var post = user.posts.build({title: 'Hello world'});
    post.save(console.log);
});
```

The scope and the getter take a callback; they do not return a promise.
There is no `hasAndBelongsToMany`.

#### Setup Validations

```js
User.validatesPresenceOf('name', 'email')
User.validatesLengthOf('password', {min: 5, message: {min: 'Password is too short'}});
User.validatesInclusionOf('gender', {in: ['male', 'female']});
User.validatesExclusionOf('domain', {in: ['www', 'billing', 'admin']});
User.validatesNumericalityOf('age', {int: true});
User.validatesUniquenessOf('email', {message: 'email is not unique'});

user.isValid(function (valid) {
    if (!valid) {
        return console.log(user.errors); // hash of errors {attr: [errmessage, errmessage, ...], attr: ...}
    }
});
```

Every options object takes `message` (a string, or one per failed
check), and `if` / `unless` (a function, or the name of a method or a
property of the instance) to run the validation only sometimes. A `null`
or empty value fails a validation unless `allowNull` or `allowBlank` is
set.

`isValid()` answers with a promise without a callback:
`const valid = await user.isValid();`. `save`, `create` and
`updateAttributes` validate first, and answer a `ValidationError` whose
`details.instance.errors` holds the messages.

#### Custom Validations
Recomended async.
##### Sync

```js
function userNameValidator(err) {
     if (this.name === 'bad') { err(); }
}

User.validate('name', userNameValidator, {message: 'Bad name'});

var user = new User({name: 'Peter'});
user.isValid(function (valid) { valid; // true });
user.name = 'bad';
user.isValid(function (valid) { valid; // false });
```

##### Async

```js
function userNameValidator(err, done) {
    var user = this;
    process.nextTick(function () {
         if (user.name === 'bad') { err(); }
         done();
    });
}

User.validateAsync('name', userNameValidator, {message: 'Bad name'});

var user = new User({name: 'Peter'});

user.isValid(function (isValid) {
     isValid; // true
})
user.name = 'bad';
user.isValid(function (isValid) {
     isValid; // false
})
```
