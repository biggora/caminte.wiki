[Back to Overview](https://github.com/biggora/caminte/wiki)

_This page describes the source in the repository._

<a name="middleware"></a>
#### Middleware (Hooks)

A hook is a static function of the model. The `before` hooks get `next`,
which they call to go on; the `after` hooks get `done`. The instance is `this`.

    - afterInitialize
    - beforeValidation
    - afterValidation
    - beforeCreate
    - afterCreate
    - beforeSave
    - afterSave
    - beforeUpdate
    - afterUpdate
    - beforeDestroy
    - afterDestroy

```javascript
// a timestamp: beforeSave runs on save() of a new record and of an
// existing one, and what is written is taken from the instance after it
User.beforeSave = function (next) {
    this.updated_ts = new Date();
    next();
};

// the second argument of beforeUpdate is what is about to be written
User.beforeUpdate = function (next, data) {
    data.updated_ts = new Date();
    next();
};
```

A hook that saves the instance (`afterUpdate` calling `this.save()`) runs
again on every save, without end. A hook cannot answer with an error: it
calls `next`, or it throws, which rejects the call.

`afterInitialize` gets no callback: it runs in the constructor, and
returns.

<a name="object-lifecycle"></a>
#### Object lifecycle:

```javascript
var user = new User;
// afterInitialize
user.save(callback);
// beforeSave
// beforeCreate        (a new record; beforeUpdate for an existing one)
// afterCreate         (afterUpdate)
// afterSave
// callback
user.updateAttribute('email', 'email@example.com', callback);
// beforeSave
// beforeUpdate
// afterUpdate
// afterSave
// callback
user.destroy(callback);
// beforeDestroy
// afterDestroy
// callback
User.create(data, callback);
// beforeValidation, afterValidation   (when the model has validations)
// beforeCreate
// afterCreate
// callback
```

Every save runs the validation first (`beforeValidation`,
`afterValidation`), and answers a `ValidationError` for an invalid
record. `Model.create()` does not run the save hooks.

Read the tests for usage examples: `test/schema/hooks.js` and
`test/schema/validation.js` in the repository.
