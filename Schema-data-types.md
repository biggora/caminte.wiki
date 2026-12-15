[Back to Overview](https://github.com/biggora/caminte/wiki)

_This page describes the source in the repository. In the release on npm (0.4.1) a `Blob` property is a text column, and `Float` and `Double` are other columns than here._

<a name="types"></a>
#### Types

The types are on an instance of the schema: `schema.Text`, `schema.JSON`,
`schema.UUID`, ... `String`, `Number`, `Boolean` and `Date` are the
JavaScript constructors. `Schema.Text` and `Schema.JSON` are statics of
the class as well.

#### Relational databases

<table border="0" cellpadding="5">
    <thead>
    <tr>
        <th rowspan="2">
            Caminte<br/> Typenames
        </th>
        <th align="center" colspan="4">Column in the adapter</th>
    </tr>
    <tr>
        <th align="center">mysql</th>
        <th align="center">postgres</th>
        <th align="center">sqlite3</th>
        <th align="center">firebird</th>
    </tr>
    </thead>
    <tbody>
    <tr><td align="center" valign="top">String</td><td align="center">VARCHAR(255)</td><td align="center">varchar</td><td align="center">VARCHAR(255)</td><td align="center">Varchar(255)</td></tr>
    <tr><td align="center" valign="top">Text</td><td align="center">TEXT</td><td align="center">text</td><td align="center">TEXT</td><td align="center">Blob sub_type 1</td></tr>
    <tr><td align="center" valign="top">Json</td><td align="center">TEXT</td><td align="center">json</td><td align="center">TEXT</td><td align="center">Blob sub_type 1</td></tr>
    <tr><td align="center" valign="top">Number</td><td align="center">INT(11)</td><td align="center">integer</td><td align="center">INTEGER(11)</td><td align="center">Double precision</td></tr>
    <tr><td align="center" valign="top">Integer</td><td align="center">INT(11)</td><td align="center">integer</td><td align="center">INTEGER(11)</td><td align="center">Blob sub_type 1</td></tr>
    <tr><td align="center" valign="top">Float</td><td align="center">REAL</td><td align="center">double precision</td><td align="center">REAL</td><td align="center">Blob sub_type 1</td></tr>
    <tr><td align="center" valign="top">Real<br/>Double</td><td align="center">REAL</td><td align="center">real</td><td align="center">REAL</td><td align="center">Blob sub_type 1</td></tr>
    <tr><td align="center" valign="top">Boolean<br/>Tinyint</td><td align="center">TINYINT(1)</td><td align="center">boolean</td><td align="center">BOOL</td><td align="center">Smallint</td></tr>
    <tr><td align="center" valign="top">Date<br/>Timestamp</td><td align="center">DATETIME</td><td align="center">timestamp</td><td align="center">DATETIME</td><td align="center">Timestamp</td></tr>
    <tr><td align="center" valign="top">UUID</td><td align="center">VARCHAR(255)</td><td align="center">varchar</td><td align="center">TEXT</td><td align="center">Blob sub_type 1</td></tr>
    <tr><td align="center" valign="top">TimeUUID</td><td align="center">VARCHAR(255)</td><td align="center">varchar</td><td align="center">TEXT</td><td align="center">Blob sub_type 1</td></tr>
    <tr><td align="center" valign="top">CounterColumn</td><td align="center">VARCHAR(255)</td><td align="center">varchar</td><td align="center">TEXT</td><td align="center">Blob sub_type 1</td></tr>
    <tr><td align="center" valign="top">BLOB<br/>Bytes</td><td align="center">BLOB</td><td align="center">bytea</td><td align="center">BLOB</td><td align="center">Blob sub_type 1</td></tr>
    </tbody>
</table>

`limit` sets the length of a `String` column on MySQL and SQLite3 (`VARCHAR(limit)`)
and of an integer one.

A **BLOB** property is binary: a Buffer is stored as it is and comes back
as a Buffer. On MySQL, MariaDB and PostgreSQL a string given to it is
stored as its bytes in UTF-8 and comes back as a Buffer; on SQLite3 the
value is kept as it is given. A `BLOB` column holds 65535 bytes at the
most on MySQL.

A **Json** property is stored as text and parsed on the way back
(SQLite3, MySQL, MariaDB), or kept in a `json` column (PostgreSQL).

#### Document-oriented databases

MongoDB, Mongoose, TingoDB, CouchDB, RethinkDB, Riak, ArangoDB and
Couchbase keep the value as the document holds it; the type of a
property matters there for the default, and for the adapters that make
an index of it. Neo4j keeps the properties of the node, with a
uniqueness constraint on the id. Cassandra has a CQL type for each one
(`uuid` for UUID and TimeUUID, `counter` for CounterColumn, `blob` for
Blob, `text` for String, Text and Json).

The memory adapter keeps every value as it is given.
