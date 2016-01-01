[Back to Overview](https://github.com/biggora/caminte/wiki)

#### Define Model
Models are defined through the `Schema` interface.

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
Create CaminteJS Models in few minutes with [online model creator](http://www.camintejs.com/en/creator). 

#### Define Indices
```js
// Add single-column index
var User = schema.define('User', {
    email:     { type: schema.String, "null": false, unique: true },
    name:      { type: schema.String, "null": false, limit: 255, index: true },
    content:   { type: schema.Text },
    params:    { type: schema.JSON },
    date:      { type: schema.Date,   default: Date.now },
});

// Add multi-column index
var User = schema.define('User', {
    email:          { type: schema.String, "null": false },
    name:           { type: schema.String, "null": false },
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

#### Define Primary Keys
```js
var Student = schema.define("Student", {
    stuID: { type: schema.Number },
    school: { type: schema.String }
}, {
    primaryKeys: ["stuID"]
});
```
#### Accessing a Model

```js
// models also accessible in schema:
schema.models.User;
schema.models.Post;
```
