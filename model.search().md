<table width=100%>

  <tr>
    <td><h3>model.search( search )</h3></td>
  </tr>
  <tr><td></td></tr>
  <tr>
    <td>
      <br>
      <b>Description:</b> Sets the search parameters to search the top level model with the value(s) specified
      <br><br>
      <table width=100%>
        <tr>
          <td><br><b>model.search( searchString )</b></td>
        </tr>
        <tr>
          <td>
            <b>searchString</b><br>
            Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String">String</a></u><br>
            A string that will be compared to each top level value of the model. Spaces are interpreted as delimiters so each word in the string must be found to return a result. Putting words in quotations will search for the enclosed phrase.<br><br>
            <i><b>Returns</b>: An <a href="https://developer.mozilla.org/en-US/docs/Glossary/Object_reference">Object Reference</a> to the current <a href="http://bookshelfjs.org/#Model">bookshelf.js Model</a></i>
          </td>
        </tr>
        <tr>
          <td><br><b>model.search( searchObject )</b></td>
        </tr>
        <tr>
          <td>
            <a name="searchObject"><b>searchObject</b></a><br>
            Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object">Object</a></u> { search: searchString, field: fieldName, type: searchType }<br>
            <ul>
              <li>
                <b>searchString</b><br>
                Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String">String</a></u><br>
                A string that will be compared to each top level value of the model.
              </li>
              <li>
                <b>fieldName</b><br>
                Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String">String</a></u><br>
                Optional: The name of the field to search. If omitted, all fields will be searched.
              </li>
              <li>
                <b>searchType</b><br>
                Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String">String</a></u><br>
                Optional: <i>basic</i> or <i>regex</i>. If omitted, defaults to <i>basic</i>. If <i>regex</i> the searchString will be interpreted as a regex.
              </li>   
            </ul>
            An object containing search parameters.<br><br>
            <i><b>Returns</b>: An <a href="https://developer.mozilla.org/en-US/docs/Glossary/Object_reference">Object Reference</a> to the current <a href="http://bookshelfjs.org/#Model">bookshelf.js Model</a></i>
          </td>
        </tr>
        <tr>
          <td><br><b>model.search( searchArray )</b></td>
        </tr>
        <tr>
          <td>
            <b>searchString</b><br>
            Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/array">Array</a></u> of <u><a href="#searchObject">searchObject</a></u><br>
            An array of search objects that will require all searches to be found to return a result.<br><br>
            <i><b>Returns</b>: An <a href="https://developer.mozilla.org/en-US/docs/Glossary/Object_reference">Object Reference</a> to the current <a href="http://bookshelfjs.org/#Model">bookshelf.js Model</a></i>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>
