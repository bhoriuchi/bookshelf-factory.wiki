| <h3>factory.clone( `model` )</h3> |
|:--|
| **Description:** Creates a new copy of the factory model passed to it and initializes all of the factory specific variables. You will find this necessary when performing multiple separate transactions on the same model. Since the transaction is kept in the models _var hash, when it has been completed it is not cleaned up in order to support chaining methods. In general it is best practice to use this method on each use of the model. |
|  |
| <br>**factory.clone(** `model` **)** |
| **model**<br>Type: [Bookshelf.js Model](http://bookshelfjs.org/#section-Model)<br>Typically a model created by the factory.create() method, but can also be a regular Bookshelf.js model.<br>***Returns***: A new [Bookshelf.js Model](http://bookshelfjs.org/#section-Model) that has been initialized</i> |
| <br> |
