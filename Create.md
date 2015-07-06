# Create
---
The *.create()* function takes a [knex-schemer schema definition format](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition) aka **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)** that has optionally been [extended](https://github.com/bhoriuchi/bookshelf-factory/wiki/Define-Schema) as its only argument and produces a JavaScript object containing the model names as keys and their respective models as values

---
##### Example
```js
var models = factory.create(schema);
```


