<table width=100%>

  <tr>
    <td><h3>factory.time([options])</h3></td>
  </tr>
  <tr><td></td></tr>
  <tr>
    <td>
      <br>
      <b>Description:</b> Gets the current time
      <br><br>
      <table width=100%>
        <tr>
          <td><br><b>factory.time( [options] )</b></td>
        </tr>
        <tr>
          <td>
            <b>options</b>
            Type: <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object">Object</a></u> { transacting: transaction }<br>
            <ul>
              <li>
                <b>transacting</b><br>
                Type: <u><a href="http://bookshelfjs.org/#Bookshelf-instance-transaction">bookshelf.js transaction</a></u><br>
                Optional: Uses an existing transaction to query the database for the current time
              </li>
            </ul>
            Options to use when querying the time<br><br>
            <i><b>Returns</b>: A <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/promise">Promise</a></u> that resolves to a <u><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number">Number</a></u> representing the current <u><a href="https://en.wikipedia.org/wiki/Unix_time">UNIX time</a></u></i>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>
