# Set-Up & Require
---
There are a few options for requiring the bookshelf-factory module. Essentially an instance of knex, bookshelf, and knex-schemer are required. bookshelf-factory can create all three of these for you given a knex database configuration, or you can specify each individually if you have already required them in your project
<br>
##### Example of Database config as an argument
---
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
```
<br>
##### Example of only a knex instance as an argument
---
```js
// pass already required knex instance as an argument
var factory = require('bookshelf-factory')({knex: knex});
```
<br>
##### Example of only a bookshelf instance as an argument
---
```js
// pass already required bookshelf instance as an argument
var factory = require('bookshelf-factory')({bookshelf: bookshelf});
```
<br>
##### Example of knex, bookshelf, and knex-schemer as arguments
---
```js
// pass already required knex, bookshelf, and knex-schemer
// instances as arguments
var factory = require('bookshelf-factory')({
  knex: knex,
  bookshelf: bookshelf,
  schemer: schemer
});
```
