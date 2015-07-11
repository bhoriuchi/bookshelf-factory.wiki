# Save Resource
---
.saveResource() allows you to save a model along with relationships. The .saveResource() function can be used to both create and update model entities.

## Creating a new entry
---
To create a new entry pass a JavaScript object with the required fields to the .saveResource() function. If the table uses an auto-increment field for its id, this can be omitted

##### Example
```js
// create the models
var models = factory.create(schema);

// forge a survivor and save it w/o the id field to create a new entry
models.survivor.forge().saveResource({
    name: 'Jacob',
    station_id: 1
}).then(function(results) {

    // print the results
    console.log(results);
});
```

## Updating an entry
---
Updating an entry is done identically to creating except that updating requires the id in the parameter. Updating also does not require all fields, you can provide only those fields that should be updated and their values

##### Example
```js
// create the models
var models = factory.create(schema);

// forge a survivor and save it w/o the id field to create a new entry
models.survivor.forge().saveResource({
    sid: 15,
    station_id: 2
}).then(function(results) {

    // print the results
    console.log(results);
});
```

## Relationships
---
related fields can also be updated by providing the related table's column id

##### Example if related groups
```js
// create the models
var models = factory.create(schema);

// forge a survivor and save it w/o the id field to create a new entry
models.survivor.forge().saveResource({
    name: 'Jacob',
    station_id: 1,
    groups: [1, 2]
}).then(function(results) {

    // print the results
    console.log(results);
});
```