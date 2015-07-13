# Delete Resource
---
.deleteResource() removes a resource specified by its id. By default, the function checks for existing relationships and fails if any hasOne or hasMany relationships exist. If you want to attempt to set any relationships to null, call the function with a {force: true} option

**.deleteResource(** id, [options] **)**

---

##### Example of a basic delete
```js
// create the models
var models = factory.create(schema);

// forge a survivor and save it w/o the id field to create a new entry
models.survivor.forge()
    .deleteResource(22)
    .then(function(results) {

    // print the results
    console.log(results);
});
```

##### Example of a force delete
```js
// create the models
var models = factory.create(schema);

// forge a survivor and save it w/o the id field to create a new entry
models.survivor.forge()
    .deleteResource(22, {force: true})
    .then(function(results) {

    // print the results
    console.log(results);
});
```
