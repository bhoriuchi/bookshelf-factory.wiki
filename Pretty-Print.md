# Pretty Print
### Deprecated as of v0.1.3
---
The **.pretty()** function can be chained onto your request to produce a formatted JSON string. The function takes as an optional argument a spacing string. By default 2 spaces are used for each indent

---
**.pretty(** [spacing] **)**
* **spacing**: a string that will be used in place of indent

##### Basic Example
```js
// call the create function to create all the models
var models = factory.create(schema);

// forge the model and get all of its resources
models.survivor.forge()
.pretty()
.getResources().then(function(results) {

    // pretty print the results to the console
    console.log(results);
}); 
```

##### Custom Spacing
```js
// call the create function to create all the models
var models = factory.create(schema);

// forge the model and get all of its resources
models.survivor.forge()
.pretty('    ')
.getResources().then(function(results) {

    // pretty print the results to the console
    console.log(results);
}); 
```

