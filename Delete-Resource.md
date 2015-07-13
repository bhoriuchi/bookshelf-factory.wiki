# Delete Resource
---
.deleteResource() removes a resource specified by its id. By default, the function checks for existing relationships and fails if any hasOne or hasMany relationships exist. If you want to attempt to set any relationships to null, call the function with a {force: true} option

**.deleteResource(** id, [options] **)**

---

##### Example of a basic delete
```js
models.survivor.forge().deleteResource(20);
```

##### Example of a force delete
```js
models.survivor.forge().deleteResource(20, {force: true});
```
