
Starting a line with a | creates a table. Just think of |'s as the verticle lines in a table.

So:

	  |! heading | non-heading cell |
	  | this is another | and the final cell |

creates:

    <table>
      <tr>
        <th>heading</th>
        <td>non-heading cell</td>
      </tr>
      <tr>
        <td>this is another</td>
        <td>and the final cell</td>
      <tr>
    </table>
