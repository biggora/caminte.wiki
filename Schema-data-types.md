## section under development
***
[Back to Overview](https://github.com/biggora/caminte/wiki)

#### Relational databases
<table border="0" cellpadding="5">
    <thead>
    <tr>
        <th rowspan="2">
            Caminte<br/> Typenames
        </th>
        <th align="center" colspan="5">Cast in adapters</th>
    </tr>
    <tr>
        <th align="center">mysql</th>
        <th align="center">postgres</th>
        <th align="center">sqlite3</th>
        <th align="center">firebird</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td align="center" valign="top">
            Number
        </td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Integer
        </td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Float
        </td>
        <td align="center">FLOAT</td>
        <td align="center">DOUBLE PRECISION</td>
        <td align="center">REAL</td>
        <td align="center">REAL</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Double
        </td>
        <td align="center">FLOAT</td>
        <td align="center">DOUBLE PRECISION</td>
        <td align="center">REAL</td>
        <td align="center">REAL</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Real
        </td>
        <td align="center">REAL</td>
        <td align="center">REAL</td>
        <td align="center">REAL</td>
        <td align="center">REAL</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Bolean
        </td>
        <td align="center">TINYINT</td>
        <td align="center">BOOLEAN</td>
        <td align="center">BOOLEAN</td>
        <td align="center">BOOLEAN</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Date
        </td>
        <td align="center">DATETIME</td>
        <td align="center">TIMESTAMP</td>
        <td align="center">DATETIME</td>
        <td align="center">DATETIME</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            String
        </td>
        <td align="center">VARCHAR</td>
        <td align="center">VARCHAR</td>
        <td align="center">VARCHAR</td>
        <td align="center">VARCHAR</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Text
        </td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Json
        </td>
        <td align="center">TEXT</td>
        <td align="center">JSON</td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            BLOB<br>
            <i>no datatype specified</i>
        </td>
        <td align="center">NONE</td>
        <td align="center">NONE</td>
        <td align="center">NONE</td>
        <td align="center">NONE</td>
    </tr>
    </tbody>
</table>
<!-- Document-oriented DB 
#### Document-oriented databases
<table border="0" cellpadding="5">
    <thead>
    <tr>
        <th></th>
        <th align="center">mongodb</th>
        <th align="center">riak</th>
        <th align="center">rethlink</th>
        <th align="center">couchdb</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td align="center" valign="top">
            Number
        </td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Integer
        </td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
        <td align="center">INTEGER</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Float
        </td>
        <td align="center">FLOAT</td>
        <td align="center">DOUBLE PRECISION</td>
        <td align="center">REAL</td>
        <td align="center">REAL</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Real
        </td>
        <td align="center">REAL</td>
        <td align="center">DOUBLE PRECISION</td>
        <td align="center">REAL</td>
        <td align="center">REAL</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Bolean
        </td>
        <td align="center">TINYINT</td>
        <td align="center">BOOLEAN</td>
        <td align="center">BOOLEAN</td>
        <td align="center">BOOLEAN</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Date
        </td>
        <td align="center">DATETIME</td>
        <td align="center">timestamp</td>
        <td align="center">DATETIME</td>
        <td align="center">DATETIME</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            String
        </td>
        <td align="center">VARCHAR</td>
        <td align="center">VARCHAR</td>
        <td align="center">VARCHAR</td>
        <td align="center">VARCHAR</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Text
        </td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            Json
        </td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
        <td align="center">TEXT</td>
    </tr>
    <tr>
        <td align="center" valign="top">
            BLOB<br>
            <i>no datatype specified</i>
        </td>
        <td align="center">NONE</td>
        <td align="center">NONE</td>
        <td align="center">NONE</td>
        <td align="center">NONE</td>
    </tr>
    </tbody>
</table>
-->