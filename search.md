<table width=100%>
  <tr><td></td></tr>
  <tr>
    <td><b>model.search( search )</b></td>
  </tr>
  <tr>
    <td>
      <br>
      <b>Description:</b> Searches the top level model with the value specified
      <br><br>
      <table width=100%>
        <tr>
          <td><b>model.search( searchString )</td>
        </tr>
        <tr>
          <td>
            <b>searchString</b><br>
            Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String">String</a></u><br>
            A string that will be compared to each top level value of the model. Spaces are interpreted as delimiters so each word in the string must be found to return a result. Putting words in quotations will search for the enclosed phrase.
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| search | object | 

**[search]** *Array or String*

&nbsp;&nbsp;&nbsp;&nbsp;Array
* **[searchObject]**
  * **[search]** *String*
<br>
    The search string
  * **[field]** *String*
<br>
    Optional: The field name to search in. If omitted all fields will be searched
  * **[type='basic']** *String*
<br>
    Optional: Takes value 'basic' or 'regex'. The search parameter will be interpreted as either a basic string or regex

&nbsp;&nbsp;&nbsp;&nbsp;String

* **[searchString]** *String*
  * Global search string
