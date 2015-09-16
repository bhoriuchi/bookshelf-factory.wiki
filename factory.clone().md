<table width=100%>

  <tr>
    <td><h3>factory.clone(model)</h3></td>
  </tr>
  <tr><td></td></tr>
  <tr>
    <td>
      <br>
      <b>Description:</b> Creates a new copy of the factory model passed to it and initializes all of the factory specific variables. You will find this necessary when using transactions on the same model. Since the transaction is kept in the models _var hash, when it has been completed it is not cleaned up in order to support chaining methods.
      <br><br>
      <table width=100%>
        <tr>
          <td><br><b>factory.clone( model )</b></td>
        </tr>
        <tr>
          <td>
            <b>model</b><br>
            Type: <u><a href="http://bookshelfjs.org/#section-Model">Bookshelf.js Model</a></u><br>
            Typically a model created by the factory.create() method, but can also be a regular Bookshelf.js model.<br>
            <i><b>Returns</b>: A new <a href="http://bookshelfjs.org/#section-Model">Bookshelf.js Model</a> that has been initialized</i>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>