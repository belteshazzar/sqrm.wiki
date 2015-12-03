Starting a line with an * creates a list, the number of *'s specifies the nesting level. Lists are always numbered (you'll have to use css to make a numbered list an dot point list).

So:

    * list item
    ** sub item
    ** sub item 2
    * another list item

creates:

    <ol>
      <li>list item
        <ol>
          <li>sub item</li>
          <li>sub item 2</li>
        </ol>
      </li>
      <li>another list item</li>
    </ol>
