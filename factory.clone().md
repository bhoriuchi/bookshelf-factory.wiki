| Description |
|:--|
| Creates a new copy of the factory model passed to it and initializes all of the factory specific variables. You will find this necessary when performing multiple separate transactions on the same model. Since the transaction is kept in the models _var hash, when it has been completed it is not cleaned up in order to support chaining methods. In general it is best practice to use this method on each use of the model. |
|  |
| <br>**factory.clone(** `model` **)** |
| *`Parameters`*<br>**`model`** [`Bookshelf.js Model`](http://bookshelfjs.org/#section-Model)<br>&nbsp;&nbsp;&nbsp;&nbsp;A model created by `factory.create()`, or `Bookshelf.Model.Extend()`.<br><br>*`Returns:`* [`Bookshelf.js Model`](http://bookshelfjs.org/#section-Model) |
| <br> |
