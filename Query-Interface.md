Rows and Documents can be retrieved through several static helper methods of models.

Any model method which involves specifying query conditions can be executed two ways:

When a callback function:

is passed, the operation will be executed immediately with the results passed to the callback.
is not passed, an instance of Query is returned, which provides a special QueryBuilder interface for you.
Let's take a look at what happens when passing a callback:

### Query Interface API
* [where](#where)
* [gt](#gt)
* [gte](#gte)
* [lt](#lt)
* [lte](#lte)
* [ne](#ne)
* [in, inq] (#in)
* [nin](#nin)
* [regex](#regex)
* [like](#like)
* [nlike](#nlike)
* [sort, order](#sort)
* [group](#group)
* [asc](#asc)
* [desc](#desc)
* [limit](#limit)
* [skip](#skip)
* [slice](#slice)
* [between](#between)

#### Example Queries
```javascript
var Query = User.find();
Query.where('active', 1);
Query.order('id DESC');
Query.run({}, function(err, users) {
   // your code here
});
```
<a name="where"></a>
#### #where(key, val)

```javascript
var Query = User.find();
Query.where('userId', user.id);
Query.run({}, function(err, count){
   // your code here
});
// the same as prev
User.find({where: {userId: user.id}}, function(err, users){
   // your code here
});
```
<a name="gt"></a>
#### #gt(key, val)

Specifies a greater than expression.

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

Specifies a greater than or equal to expression.

```javascript
Query.gte('userId', 100);
Query.where('userId').gte(100);
// the same as prev
User.find({
      where: {
         userId: {
              gte : 100
         }
      }
    }}, function(err, users){
   // your code here
});
```
<a name="lt"></a>
#### #lt(key, val)

Specifies a less than expression.

```javascript
Query.lt('visits', 100);
Query.where('visits').lt(100);
// the same as prev
Post.find({
      where: {
         visits: {
              lt : 100
         }
      }
    }}, function(err, posts){
   // your code here
});
```
<a name="lte"></a>
#### #lte(key, val)

Specifies a less than or equal to expression.

```javascript
Query.lte('visits', 100);
Query.where('visits').lte(100);
// the same as prev
Post.find({
      where: {
         visits: {
              lte : 100
         }
      }
    }}, function(err, posts){
   // your code here
});
```
<a name="ne"></a>
#### #ne(key, val)

Matches all values that are not equal to the value specified in the query.

```javascript
Query.ne('userId', 100);
Query.where('userId').ne(100);
// the same as prev
User.find({
      where: {
         userId: {
              ne : 100
         }
      }
    }}, function(err, users){
   // your code here
});
```
<a name="in"></a>
#### #in(key, val)

Matches any of the values that exist in an array specified in the query.

```javascript
Query.in('userId', [1,5,7,9]);
Query.where('userId').in([1,5,7,9]);
// the same as prev
User.find({
      where: {
         userId: {
              in : [1,5,7,9]
         }
      }
    }}, function(err, users){
   // your code here
});
```
<a name="regex"></a>
#### #regex(key, val)

Selects rows where values match a specified regular expression.

```javascript
Query.regex('title', 'intel');
Query.where('title').regex('intel');
// the same as prev
Post.find({
      where: {
         title: {
              regex : 'intel'
         }
      }
    }}, function(err, posts){
   // your code here
});
```
<a name="like"></a>
#### #like(key, val)

Pattern matching using a simple regular expression comparison.

```javascript
Query.like('title', 'intel');
// the same as prev
Post.find({
      where: {
         title: {
              like : 'intel'
         }
      }
    }}, function(err, posts){
   // your code here
});
```
<a name="nlike"></a>
#### #nlike(key, val)

Pattern not matching using a simple regular expression comparison.

```javascript
Query.nlike('title', 'intel');
// the same as prev
Post.find({
      where: {
         title: {
              nlike : 'intel'
         }
      }
    }}, function(err, posts){
   // your code here
});
```
<a name="nin"></a>
#### #nin(key, val)

Matches values that do not exist in an array specified to the query.

```javascript
Query.nin('id', [1,2,3]);
// the same as prev
Post.find({
      where: {
          title : {
                   nin : [1,2,3]
          }
      }
    }}, function(err, posts){
   // your code here
});
```
<a name="sort"></a>
#### #sort(key, val)

Sets the sort column and direction.

```javascript
Query.sort('title DESC');
Query.sort('title', 'DESC');
// the same as prev
Post.find({
      order: 'title DESC'
    }}, function(err, posts){
   // your code here
});
```
<a name="group"></a>
#### #group(key)

Sets the group by column.

```javascript
Query.group('title');
// is the same as
Post.find({
      group: 'title'
    }}, function(err, posts){
   // your code here
});
```
<a name="asc"></a>
#### #asc(key)

Sets the sort column and direction ASC.

```javascript
Query.asc('title');
// is the same as
Query.sort('title ASC');
// the same as prev
Post.find({
      order: 'title ASC'
    }}, function(err, posts){
   // your code here
});
```
<a name="desc"></a>
#### #desc(key)

Sets the sort column and direction DESC.

```javascript
Query.desc('title');
// is the same as
Query.sort('title DESC');
// the same as prev
Post.find({
      order: 'title DESC'
    }}, function(err, posts){
   // your code here
});
```
<a name="skip"></a>
#### #skip(val)

The skip method specifies at which row the database should begin returning results.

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

The limit method specifies the max number of rows to return.

```javascript
Query.limit(10);
// the same as prev
Post.find({
      limit: 10
    }}, function(err, posts){
   // your code here
});
```
<a name="slice"></a>
#### #slice(val)

Limits the number of elements projected from an array. Supports skip and limit slices.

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
<a name="between"></a>
#### #between(key, val)

Check whether a value is within a range of values.

```javascript
Query.between('created', ['2013-01-01','2013-01-08']);
// the same as prev
Post.find({
      where: {
         created: {
            between : ['2013-01-01','2013-01-08']
         }
      }
    }}, function(err, posts){
   // your code here
});
```