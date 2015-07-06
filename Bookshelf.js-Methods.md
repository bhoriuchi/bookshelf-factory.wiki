# Bookshelf.js Methods
---
The models created by bookshelf-factory are no different from models you would create normally except that they have a few functions and properties automatically created for you. Because of this approach, you can use all of the normal chain-able functions you would in [bookshelf.js](http://bookshelfjs.org/)

##### Example to return 1 result using the query builder and where methods
```js
// call the create function to create all the models
var models = factory.create(schema);

// forge the model and get all of its resources
models.survivor.forge()
.view('summary')
.query(function(qb) {
    qb.limit(1)
})
.where({station_id: 10})
.getResources().then(function(results) {

    // pretty print the results to the console
    console.log(JSON.stringify(results, null, ' '));
}); 
```