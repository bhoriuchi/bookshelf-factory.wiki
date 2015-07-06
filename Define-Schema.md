# Define Schema
---
bookshelf-factory extends the [knex-schemer schema definition format](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition) or **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)** to automatically build bookshelf models and create relationships. The benefit to this approach is that you can use the same object to define/create your database and build models with relationships. The **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)** is extensible by nature, so additional properties can be added as needed

---
##### bookshelf-factory **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)** Extensible Properties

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
      <td>foreignKey: &lt;foreingKey&gt;</td>
    </tr>

    <tr>
      <td>hasMany</td>
      <td>Table/Model Name</td>
      <td>foreignKey: &lt;foreingKey&gt;</td>
    </tr>

    <tr>
      <td>belongsTo</td>
      <td>Table/Model Name</td>
      <td>foreignKey: &lt;foreingKey&gt;</td>
    </tr>

    <tr>
      <td>belongsToMany</td>
      <td>Table/Model Name</td>
      <td>
        foreignKey: &lt;foreingKey&gt;
        <br>
        otherKey: &lt;otherKey&gt;
        <br>
        junction: &lt;junction table name&gt;
      </td>
    </tr>

  </tbody>
</table>