sqrm lets you format text by using two or more consecutive special characters to start or end inline formatting:

1. The number of characters that you start and end formatting with doesn't have to match, as long as its more than 2
2. If you don't match opening and closing formatting don't worry
3. All formatting is closed automatically at the end of the line. 

 style            |  tag                   | html output
------------------|------------------------| ----------------------------
bold              | `!! bold !!`           | `<b>bold</b>`
italic            | `~~ italic ~~`         | `<i>italic</i>`
underline         | `__ underline __`      | `<u>underline</u>`
strike through    | `-- strike through --` | `<del>strike through</del>`
super script      | `^^ super script ^^`   | `<sup>super script</sup>`
monospace or code | \`\`  code \`\`        |  `<code>code</code>`

All formatting can be nested like you would expect, to create bold italic text : `!!!~~ bold and italic ~~~~!!!!` creates `<b><i>bold and italic<i><b>`

# links

Links are created by using square brackets. so `[this is a link]` becomes `<a href="this is a link">this is a link</a>`. but you might see the problem, so you can specify the link and link text separately, `[www.google.com|click here for google]` becomes `<a href="www.google.com">click here for google</a>`.