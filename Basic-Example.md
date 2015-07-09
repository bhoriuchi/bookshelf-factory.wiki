# Basic Example

##### JavaScript
```js
// create a database connection config
var config = {
	"client": "mysql",
	"connection": {
		"host": "127.0.0.1",
		"user": "db",
		"password": "password",
		"database": "test",
		"charset": "utf8"
	}
};

// require the package and pass the db connection config
var factory = require('bookshelf-factory')(config);
var type    = factory.schemer.constants.type;

// define a schema in schemer format
// in this example survivor.id has the views extended property that defines
// views that property belongs to. survivor.groups also has the extended
// property belongsToMany and specifies the model to use for the relationship
var schema = {
        survivor: {
            id: {type: type.integer, primary: true, increments: true, views: ['summary']},
            name: {type: type.string, size: 200, views: ['summary']},
            groups: {belongsToMany: 'group', views: ['summary']},
            station_id: {type: type.integer},
            station: {belongsTo: 'station', views: ['summary']}
        },
        group: {
            id: {type: type.integer, primary: true, increments: true},
            name: {type: type.string, size: 100, views: ['summary']},
        },
        group_survivor: {
            survivor_id: {type: type.integer, primary: true},
            group_id: {type: type.integer, primary: true}
        },
        station: {
            id: {type: type.integer, primary: true, increments: true},
            name: {type: type.string, size: 100}
        }
    };
};

// call the create function to create all the models
var models = factory.create(schema);

// forge the model and get all of its resources
models.survivor.forge()
.pretty()
.getResources()
.then(function(results) {

    // pretty print the results to the console
    console.log(results);
});
```
##### Output
```js
[
 {
  "id": 1,
  "name": "Hugo Reyes",
  "station_id": 1,
  "groups": [
   {
    "id": 1,
    "name": "castaways",
    "_pivot_survivor_id": 1,
    "_pivot_group_id": 1
   },
   {
    "id": 4,
    "name": "oceanic6",
    "_pivot_survivor_id": 1,
    "_pivot_group_id": 4
   }
  ],
  "station": {
   "id": 1,
   "name": "Flame"
  }
 },
 {
  "id": 2,
  "name": "Sayid Jarrah",
  "station_id": 2,
  "groups": [
   {
    "id": 1,
    "name": "castaways",
    "_pivot_survivor_id": 2,
    "_pivot_group_id": 1
   },
   {
    "id": 4,
    "name": "oceanic6",
    "_pivot_survivor_id": 2,
    "_pivot_group_id": 4
   }
  ],
  "station": {
   "id": 2,
   "name": "Arrow"
  }
 }
]
```