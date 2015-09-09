<table width=100%>

  <tr>
    <td><h3>factory.transaction(callback)</h3></td>
  </tr>
  <tr><td></td></tr>
  <tr>
    <td>
      <br>
      <b>Description:</b> Allows chained bookshelf-factory methods to be executed in the same transaction.
      <br><br>
      <table width=100%>
        <tr>
          <td><br><b>factory.transaction(callback)</b></td>
        </tr>
        <tr>
          <td>
            <b>callback</b><br>
            Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/function">Function</a></u>( <u><a href="http://bookshelfjs.org/#Bookshelf-instance-transaction">Transaction</a></u> transaction ) => <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/promise">Promsie</a><br>
            A function take takes a transaction as its only parameter and returns a <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/promise">Promise</a>. The body of the function should return a bookshelf-factory method or chain.<br><br>
            <i><b>Returns</b>: A <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/promise">Promise</a></u> that resolves to the output of the method or chain</i>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

#### Example
```js
// chained transaction example
return factory.transaction(function(t) {

  // forge a model and set the transaction on it before
  // calling any of the access methods
  return global._factoryModels.list.forge()
  .transaction(t)
  .saveResource({name: 'Shopping'})
  .getResource();
})
.then(function(results) {
	console.log(JSON.stringify(results, null, '  '));
})
.caught(function(e) {
	console.log(e);
});
```