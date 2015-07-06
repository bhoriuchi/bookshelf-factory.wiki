# Get Resources
---
.getResources is a function added to every model created that combines all of the functionality of bookshelf-factory. The function takes the same arguments as fetchAll because all its really doing is calling fetchAll with the generated relations and then removing any properties that are not part of the view. By default jsonOptions are {omitPivot: true}

see bookshelf.js documentation on [fetchAll](http://bookshelfjs.org/#Model-fetchAll) for more information on arguments

---
**.getResources(** [fetchOptions], [jsonOptions] **)**


# Get Resource
---
.getResource allows you to select a single resource by id. In the background the function is using a where statement to match the id provided with the idAttribute set by the create process. The function takes the same optional options .getResources does

---
**.getResource(** id, [fetchOptions], [jsonOptions] **)**


---
##### Get Resources Example
```js
// using the schema from Basic Example

// call the create function to create all the models
var models = factory.create(schema);

// forge the model and get all of its resources
models.survivor.forge()
.getResources().then(function(results) {

    // pretty print the results to the console
    console.log(results);
}); 
```

##### Get Resource Example
```js
// using the schema from Basic Example

// call the create function to create all the models
var models = factory.create(schema);

// forge the model and get survivor 205
models.survivor.forge()
.getResource(205).then(function(results) {

    // pretty print the results to the console
    console.log(results);
}); 
```
