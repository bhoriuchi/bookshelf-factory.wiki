| Description |
|:--|
| Creates bookshelf models with `bookshelf-factory` methods and stores them in the registry under a version identifier. If no version is passed to the create method, it will be stored in the registry as version `0.0.1`. Models are accessible using the `factory.models()` method with a version number as the parameter. |
|  |
| <br>**factory.create(** `schema`, [`options`] **)** |
| *`Parameters`*<br>**`schema`** [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<br>&nbsp;&nbsp;&nbsp;&nbsp;A JSON definition of all models and relationships<br>**`[options]`** [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<br>&nbsp;&nbsp;&nbsp;&nbsp;Hash of options<br><ul><li>**`[prepareSchema=true]`** [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)<br>&nbsp;&nbsp;&nbsp;&nbsp;Allows the user to override the `prepareSchema` function</li><li>**`[version="0.0.1"]`** [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)<br>&nbsp;&nbsp;&nbsp;&nbsp;Registry key that the models will be stored in.</li></ul>*`Returns`*: [`Object Reference`](https://developer.mozilla.org/en-US/docs/Glossary/Object_reference) → [`Model Registry`](#) |
| <br> |
