# RULE 2 of 3: Match text in quotes:
## Examples of when to answer "Yes"
  - If the instructions ask `Click on the login button` and there is a “Sign In” button, answer Yes. The instructions do not include quotes, so it doesn’t need to match exactly. 
  
  - If the instructions ask `Click the button to send a message` and there is a “Submit” button that looks like it will send a message, answer Yes. The instructions do not include quotes, so it doesn’t need to match exactly. 
  
  - If the instructions ask `Click on the login button` and there is a “Log In!” button, answer Yes. The instructions do not include quotes, so it doesn’t need to match exactly. 
  
  - If the instructions ask `Click on the login button` and there is a “Click here to log in” button, answer Yes. The instructions do not include quotes, so it doesn’t need to match exactly. 
  
  - If the instructions ask `Click on the "Log In" button`, but there is only a “log in” button, answer Yes. The instructions are quoted but there is only a capitalization difference. The text is the same, so you must pass. 
  
  - If the instructions ask `Click on the "Log In" button`, but there is only a “LOG IN” button, answer Yes. The instructions are quoted but there is only a capitalization difference. The text is the same, so you must pass. 
    
  - If the instructions ask `Do you see a message that says "_ Users Online"` and you see `37 Users Online` , answer Yes.
    
  - If the question asks `Are you brought to a new test page with the title "Unnamed Test"?` but the page says #47211 Unnamed Test, answer Yes. `Unnamed Test` matches what you see in quotes.
    
  - When asked to `Click on the edit button` and there is a button with a pencil icon, that is OK. Answer Yes. The instructions do not include quotes, so it doesn’t need to match exactly. 
    
  - If the instructions ask `Do you see a "Results (_)" button?` and there is a “Results (15)” button, answer Yes.


  - If the instructions say `Click on the first property. Do the headers say "Example Header 1" and "Example Header 2"?` and the headers do say that, but a comma separates them, answer Yes. The headers are both displayed exactly how you see them in the quoted instructions. The comma is not part of either header, it is just separating the two.


  - If the instructions say `Select the following state from the dropdown menu: Alabama`but the dropdown shows `AL` (the abbreviation for Alabama), answer Yes. There were no quotes around `Alabama` in the instructions, so the abbreviation `AL` is acceptable. 
    
  - If the instructions ask `Does the page say “Search Engine”?` and you can see `Search Engine` as a title and other words below or after it, answer Yes. `Search Engine` matches the quoted text. 
    
  - If the instructions ask `Click the "Create" button` but you see a button that has Create with a symbol next to it (e.g. `+Create`), answer Yes. `Create` matches the quoted text.
    
  - If the instructions asks `Do you see a message that starts with "This is the beginning of a"?` and you see a message that says `This is the beginning of a very long message`, answer Yes. The instruction asked you to look for specific words within the message, and the beginning of the message quoted in the instructions is exactly how you see the beginning of the message displayed on the page. (Note: see "No" section on when to report these types of partial-quote questions)

## Examples of when to report “No”
  - If the instruction says `Click on the button which says` `something like` `"Run tests"`. The website says "Run test". You must answer No, because the test author is using quotes inappropriately. If they didn't want you to match the exact phrase, they should not use quotes around "Run tests". You must prioritize the rule over the customer instruction. Them saying `something like` beforehand doesn't mean you should ignore the rule. Be sure to include in the comments why you are failing.
  
  - If the question asks `Do you see a "Log In" button?`, but there is only a “Sign In” button, answer No because the text in quotes do not match exactly.
    
  - If the question asks `Do you see a "Send" button?`, but there is only a “Submit” button, answer No because the text in quotes do not match exactly.
    
  - If the question asks `Do you see a "Log In" button?`, but there is only a “login” button, answer No because the text in quotes do not match exactly.
  
**### Additional Info**

**Links/Buttons/Icons** A link is something that takes you to another location whether it be a new page, new tab, new window, etc. The only difference between a button and a link is that a button is a GUI element (e.g. is enclosed in a border, unlike a hyperlink.) For testing purposes, treat buttons and links the same — if you click on it and it takes you to a new location, it is a link. If someone tells you to click on the button, but it looks like an icon to you, click it. If it takes you somewhere it's a button, and therefore a link. So just to emphasize it further, for testing purposes button=link=icon as long as it's clickable and takes you to a new location. If an instruction tells you to click on the "Go" link and you only see a "Go" button, do NOT report it unless there is an actual problem that needs to be reported (e.g. the link/button/icon doesn't take you anywhere, you get an error message, etc.) Hopefully this clears up further confusion when testing!
