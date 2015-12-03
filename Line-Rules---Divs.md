Starting a line with a < creates a div. This is where indenting is important, as lines after a div that are indented become children of that div. Lets just show some examples.

Basic usage:

    <
      content
      of the div

creates:

    <div>
      <p>content</p>
      <p>of the div</p>
    </div>

If you put a word after the < it is the id of that div, so:

    <mydiv
      content
      of the div

creates:

    <div id="mydiv">
      <p>content</p>
      <p>of the div</p>
    </div>

Any text that you place after the div id is added to the class of that div:

    <mydiv freds-class
      content
      of the div

creates:

    <div id="mydiv" class="freds-class">
      <p>content</p>
      <p>of the div</p>
    </div>

But what happens if you use a html tag name ... sqrm recognises it and creates that tag instead:

    <article
      content of my article

creates:

    <article>
      <p>content of my article</p>
    </article>
