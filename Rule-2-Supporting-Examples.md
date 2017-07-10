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
  
### Additional Info
**Links/Buttons/Icons** A link is something that takes you to another location whether it be a new page, new tab, new window, etc. The only difference between a button and a link is that a button is a GUI element (e.g. is enclosed in a border, unlike a hyperlink.) For testing purposes, treat buttons and links the same — if you click on it and it takes you to a new location, it is a link. If someone tells you to click on the button, but it looks like an icon to you, click it. If it takes you somewhere it's a button, and therefore a link. So just to emphasize it further, for testing purposes button=link=icon as long as it's clickable and takes you to a new location. If an instruction tells you to click on the "Go" link and you only see a "Go" button, do NOT report it unless there is an actual problem that needs to be reported (e.g. the link/button/icon doesn't take you anywhere, you get an error message, etc.) Hopefully this clears up further confusion when testing!

### Rule 2 Questions

1. For the type of capital letter writing on quotation marks, is the rule still valid or not?
  
    a. No, you don’t have to worry about including capital letters. 
2. how much variability should I tolerate in the text is not in quotes? for example, something like *create new request* but the page says just "request - _"
 
    a. If  it’s unclear what you need to do and you can’t follow the instruction, report “No”. If it’s clear what you need to do even if wording is a bit different, answer “Yes.”
3. If the instruction ask Are you to the page titled 'This is the right page' but tha page says 'This is the right page:', what's the answer of it?
    
    a. Everything within the quotes matches, so you need to answer “Yes.” The `:` doesn’t matter — the only thing that matters is the exact text you see inside the quoted instructions.
4. If the instruction ask Are you to the page titled 'This is the right page:' but tha page says 'This is the right page', what's the answer of it?

    a. The quoted instructions ask you to look for `This is the right page:` and what you see on the page doesn’t include `:` so you need to answer “No”. 
5. There is Screenshot provided in instruction for matching with Testing page.In screenshot there is “Your Response” column is showing and matches exactly with the testing page “Your Response” column.Both screenshot provided in instruction matches exactly with the Testing page but in written instruction "Your Responses" is mentioned as column.In that situation I should report or not as mismatched text in quote. Instruction Vs Testing page-"Your Responses" Vs “Your Response”. HappyTesting!.Thanks Have a nice Day.

    a. Follow the quotes rule. If the text in quotes in the instructions do not match, then you should report it. 
6. Scenario 1 Instruction – Do you see the text “Candidate Name” on the webpage? I see the text “Candidate Names” on the webpage. Should I click YES or NO in this case. I am confused here because the text in quotation marks in the instruction is present on the webpage. It is just that the word ‘name’ on the webpage has an extra ‘s’. 
  
    a. If it’s out of the quotes, you should pass. In cases like this, the quotes rule is met so they must pass but you can leave a comment letting the user know that there is a plural, and they might want to fix it. This means you can follow the rule exactly but still alert the user in case they care.
7. Scenario 2 Instruction – Do you see a date in the format “12-July-2017” on the webpage? I see “30-July-2017” on the webpage. Should I click YES or NO in this case? 

    a. You should click No. The date you see doesn’t match the date in quoted instructions. If they wanted you to only be looking for the format, the test author shouldn’t have used quoted text in the instructions. 
8. Scenario 3 Instruction – Do you see the text “Welcome” in “ITALICS” on the page? I see the text “Welcome” in italics on the page. Should I click YES or NO in this case? 

    a. If you see the text in italics on the page, click YES. This is a good example of a scenario where you can leave a comment for the user explaining that the quotes around “ITALICS” might confuse testers, and they may want to adjust the instructions.
9. Scenario 4 Instruction – Do you see something like “How are you?” on the page? I see the text “How are you?” on the page. But should I click NO in this case to tell the test author to not use quotation marks with words which are variable since he said – something like.

    a. In this case, it matches up exactly, so you should answer “Yes.” But if it did’t match up exactly, you need to report “No.” If the test author doesn’t want you looking for an exact match, they shouldn’t use quotes. 
10. What if TA asked to look for "Random: Example", and I found "Random:" and "Example" in a table, and it doesn't have space between those 2 words. What if the space between those 2 words is not actually a space? To be specific, a test asked me to look for "Environment: QA". I found "Environment" and "QA" in 2 different columns. There is no space between them. There may be '↹' (Tab) or '↵' (Return), but definitely it's not a space. Should I report it?

    a. This falls into failing the perfect match. It’s all together in quotes so it has to match the format. You should click NO.
11. "Click on the 'edit' button" -> the button is only a pencil icon, yes or no? /\/\/\/\

    a. If they used quotes around “edit button” to represent a symbol on the page, you need to answer “No.” If they want you to look for a symbol, they shouldn’t use quoted text. They should describe the symbol without using quotes. 
12. Could you please include an example where the text involves name, place, title and other proper nouns and how to handle them?

    a. Follow the quotes rule.
13. In order to sign the contract there is "I Agree" but next to the checkbox is I have read...., technically I could not sign the contract.

    a. This is tester pointing out the the language at the end of the contract doesn’t match up
14. About this "something like" followed by a quoted citation rule. Do we need to report it even if the quoted citation after "something like" matches? For example, there is a Rainforest API hit that says "Do you see something like '[Uploading screenshot.png ...]'?" and indeed we see '[Uploading screenshot.png ...]' on the page. Should I report it or not? Thanks in advance!

    a. If it matches exactly, you should answer “Yes.” But if it did’t match up exactly, you need to report “No.” If the test author doesn’t want you looking for an exact match, they shouldn’t use quotes. 
