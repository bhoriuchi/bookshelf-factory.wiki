<table width=100%>

  <tr>
    <td><h3>factory.create(schema, [options])</h3></td>
  </tr>
  <tr><td></td></tr>
  <tr>
    <td>
      <br>
      <b>Description:</b> Creates bookshelf models with bookshelf-factory methods and stores them in the registry under a version identifier. If no version is passed to the create method, it will be stored in the registry as version 0.0.1. Models are accessible using the factory.models() method with a version number as the parameter.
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
                <b>prepareSchema=true</b><br>
                Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean">Boolean</a></u><br>
                Optional: Tells the method what action to take when preparing the schema. Defaults to true
              </li>
              <li>
                <b>version=0.0.1</b><br>
                Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String">String</a></u><br>
                Optional: Tells the method under what registry key to store the models. Defaults to "0.0.1"
              </li>
            </ul>
            Options to use when creating bookshelf.js models<br><br>
            <i><b>Returns</b>: An <a href="https://developer.mozilla.org/en-US/docs/Glossary/Object_reference">Object Reference</a> to the version's model registry</i>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>