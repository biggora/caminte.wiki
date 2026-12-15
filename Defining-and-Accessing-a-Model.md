[Back to Overview](https://github.com/biggora/caminte/wiki)

_This page describes the source in the repository._

### Defining a Model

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

The properties, the indices and the primary keys:
[Defining a Model](https://github.com/biggora/caminte/wiki/Defining-a-Model#define-model).

<a name="accessing"></a>
### Accessing a Model

```javascript
// models also accessible in schema, under the name they were defined with:
schema.models.User;
schema.models.Post;
```
