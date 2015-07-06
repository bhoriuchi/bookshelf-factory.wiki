# Define Schema
---
bookshelf-factory extends the [knex-schemer schema definition format](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition) aka the **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)** to automatically build bookshelf models and create relationships. The benefit to this approach is that you can use the same object to define/create your database and build models with relationships. The **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)** is extensible by nature, so additional properties can be added as needed.

Additionally you can use the [**.prepareSchema(** *schema* **)**](https://github.com/bhoriuchi/bookshelf-factory/wiki/Prepare-Schema) function to fill in relationship values and create junction tables for you

---
##### bookshelf-factory **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)** Extensible Properties

<br>
###### Relationships
<table>
  <thead>
    <th>Property</th>
    <th>Value</th>
    <th>Modifier(s)</th>
  </thead>
  <tbody>
    <tr>
      <td>hasOne</td>
      <td>Table/Model Name</td>
      <td>foreignKey: &lt;foreignKey&gt;</td>
    </tr>

    <tr>
      <td>hasMany</td>
      <td>Table/Model Name</td>
      <td>foreignKey: &lt;foreignKey&gt;</td>
    </tr>

    <tr>
      <td>belongsTo</td>
      <td>Table/Model Name</td>
      <td>foreignKey: &lt;foreignKey&gt;</td>
    </tr>

    <tr>
      <td>belongsToMany</td>
      <td>Table/Model Name</td>
      <td>
        foreignKey: &lt;foreignKey&gt;
        <br>
        otherKey: &lt;otherKey&gt;
        <br>
        junction: &lt;junction table name&gt;
      </td>
    </tr>

  </tbody>
</table>

<br>
###### [bookshelf.js](http://bookshelfjs.org/) model
*By default bookshelf-factory already extends idAttribute and tableName for you, along with determining withRelated for each model*

<table>
  <thead>
    <th>Property</th>
    <th>bookshelf.js property</th>
    <th>Value</th>
  </thead>
  <tbody>
    <tr>
      <td>extendProto</td>
      <td>protoProps of bookshelf.Model.extend()</td>
      <td>object or function</td>
    </tr>
    <tr>
      <td>extendClass</td>
      <td>classProperties of bookshelf.Model.extend()</td>
      <td>object or function</td>
    </tr>
  </tbody>
</table>

<br>
###### Views
To define a view, for each column that will participate in the view add a ***views*** property. The value of the property should be an array of view names the column will participate in. 

For columns that define a relationship to another model, all properties of that model will participate in the specified view unless the related model has the view defined on 1 or more properties in that model

---
##### Example
```js
// use the knex-schemer constants to define types
var c = factory.schemer.constants;

// define the schema
var schema = {
  survivor: {
    sid: {
      type: c.type.integer,
      primary: true,
      increments: true, 
      views: ['summary']
    },
    name: {
      type: c.type.string,
      size: 100,
      views: ['summary', 'minimum']
    },
    groups: {
      belongsToMany: 'group',
      views: ['summary']
    },
    station_id: {
      type: c.type.integer
    },
    station: {
      belongsTo: 'station',
      views: ['summary']
    },
    notes: {
      type: c.type.string,
      size: 200,
      nullable: true,
      views: ['summary']
    }
  },
  group: {
    id: {
      type: c.type.integer,
      primary: true,
      increments: true
    },
    name: {
      type: c.type.string,
      size: 100,
      views: ['summary', 'minimum']
    },
  },
  station: {
    id: {
      type: c.type.integer,
      primary: true, increments: true
    },
    name: {
      type: c.type.string,
      size: 100,
      views: ['minimum']
    }
  },
  actor: {
    id: {
      type: c.type.integer,
      primary: true,
      increments: true
    },
    name: {
      type: c.type.string,
      size: 200,
      views: ['minimum']
    },
    character: {
      hasOne: 'survivor'
    }
  }
};
```