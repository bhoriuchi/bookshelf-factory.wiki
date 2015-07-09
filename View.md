# View
---
bookshelf-factory allows you define model views which are essentially a subset of the model data. To use a view, it must be defined in the [schema definition](https://github.com/bhoriuchi/bookshelf-factory/wiki/Define-Schema#views) or you can create a dynamic view by supplying a propertyArray to the **.view()** function

To use a view simply chain the **.view()** function on your request

**.view(** [viewName | propertyArray] **)**
* **viewName**: The name of the view
* **propertyArray**: An array of properties to display (dot notation can be used to display related object properties)

Chaining the **.view()** function with no arguments returns all data in the model which is the same behavior as excluding the function from the chain

---
##### Example using viewName

```js
// call the create function to create all the models
var models = factory.create(schema);

// forge the model, get all of its resources
// and display the summary view
models.survivor.forge()
.view('summary')
.getResources().then(function(results) {

    // print the results to the console
    console.log(results);
}); 
```

##### Example using propertyArray

```js
// call the create function to create all the models
var models = factory.create(schema);

// forge the model, get all of its resources
// and display the id and groups.id properties
models.survivor.forge()
.view(['id', 'groups.id'])
.getResources().then(function(results) {

    // print the results to the console
    console.log(results);
}); 
```