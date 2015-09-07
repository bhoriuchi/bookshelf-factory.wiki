# Change Log
---
* **09/07/2015**
  * Added activate, deactivate, and unpublish methods. Also finished the publish method. At this point 80% of the code from version 0.1.2 has been re-written (rough estimate).
* **08/31/2015**
  * added an optional transaction method for chained methods so that if 1 method in the chain throws an exception, the entire chain will not be committed. the factory method can be duplicated with a bookshelf/knex transaction passing the transaction object to the transaction method on the model as the first methods in the chain. example will be more clear
  * updated each operation method to look for previous results and resolve the promise before continuing. this was done to support a chained transaction
* **08/27/2015**
  * broke constants out into their own files and created a statics module. removed constants from the factory object and replaced most string literals in the code with pointers to statics module variables
  * completed re-work of deleteResource method to handle multiple deletes and deletes of versioned models
  * changed the create function to automatically run prepareSchema on the schema unless a {prepareSchema: false} is passed as the second argument to create
* **08/26/2015**
  * Introducing a major change. The get/save/remove/publish functions will now return a reference to the this object in order to support chaining the functions together (i.e. saveResource({...}).publish()). The current results from a get/save/remove/publish operation will be saved in model.results as a promise. An end() function has been added to return the results of the operation as a promise so that porting existing code to the new version only requires the addition of .end() before .then().
* **08/25/2015**
  * completed re-work of the prepareSchema function to allow multiple relations between 2 tables and better support for relationships with versioned tables
  * fixed an issue where running a schema with versioned models through prepareSchema multiple times would create versioned models of the versioned models
  * added the omitForeign option to jsonOpts to remove foreignKeys from the output
  * tested bulk saves. bulk updates need to be tested
* **08/22/2015**
  * completed re-work of the saveResource function to allow deep-saves as well as bulk-saves. still requires bulk-save testing
  * deprecated the pretty() function. this was deprecated because it introduced too much complexity when working with deep objects and it is simple enough for the developer to pretty print the output if necessary
  * re-organized project and broke most of the heavy code into one of many "utils" modules
  * added protect, transform, saveTransform, and updateTransform options but are untested as of now
* **08/18/2015**
  * re-worked getResources yet again to support global searching on versioned models
* **08/17/2015**
  * re-worked the getResources function to return deep results. also put in the ability to supply a maxDepth and failsafe for circular references to return the id and stop descending into the object. there still seems to be an issue with circular references on versioned models returning null instead of the id.
  * added search functionality. versioned models must search specific fields instead of global
* **07/30/2015**
  * added support for versioned objects in the prepareSchema and getResources methods. Still need to add support in the saveResource and deleteResource methods
* **07/13/2015**
  * completed saveResource and deleteResource functions that update relationships if present
  * published version **0.1.2** to npm
* **07/09/2015**
  * added support for default values in model creation using defaultTo property in the schema definition for the column
  * expanded save function to check for required input on save, and validate all input against its defined type. also added the ability to update junction tables when a belongsToMany relationship is defined
* **07/06/2015**
  * created wiki
  * added the ability to specify an array of properties to use as a view filter
  * added save and delete functions
* **6/26/2015**
  * Realized that chaining the view and other functions would be better than passing them as arguments, so the getResources function now only takes the parameters you would normally pass to the bookshelf.js fetch functions
  * added chainable view() function
  * added getResource() function that intelligently gets the resource based on its primary key using a specified id
  * added automatic idAttribute assignment based on primary and composite keys
  * added prepareSchema function which will create junction tables and set foreignKey values for you automatically given a relationship
  * updated to version **0.1.1**