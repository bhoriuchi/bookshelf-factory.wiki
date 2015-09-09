<table width=100%>

  <tr>
    <td><h3>factory.create(schema, [options])</h3></td>
  </tr>
  <tr><td></td></tr>
  <tr>
    <td>
      <br>
      <b>Description:</b> Creates bookshelf models with bookshelf-factory methods and stores them in global._factoryModels
      <br><br>
      <table width=100%>
        <tr>
          <td><br><b>factory.create( schema, [options] )</b></td>
        </tr>
        <tr>
          <td>
            <b>schema</b><br>
            Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object">Object</a></u><br>
            A JSON definition of all models using <a href="https://github.com/bhoriuchi/bookshelf-factory/wiki/Define-Schema">KSDF</a>.<br>
            <b>options</b>
            Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object">Object</a></u> { prepareSchema: boolean }<br>
            <ul>
              <li>
                <b>prepareSchema</b><br>
                Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean">Boolean</a></u><br>
                Optional: Tells the method what action to take when preparing the schema. Defaults to true
              </li>
            </ul>
            Options to use when creating bookshelf.js models<br><br>
            <i><b>Returns</b>: An <a href="https://developer.mozilla.org/en-US/docs/Glossary/Object_reference">Object Reference</a> to global._factoryModels</i>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>
