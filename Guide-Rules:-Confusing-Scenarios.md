Our test guide has some pretty strict rules! Here are a few scenarios you might find yourself in, along with what you should do. Of course this doesn't cover everything you may encounter, but hopefully these examples provide enough information that you can apply these concepts next time you're confused about what to do.


## **Examples of when your work will be rejected**
* You answered a question with "yes" that should have been answered with "No"
* You answered a question with "no" that should have been answered with "Yes"
* You don't follow test instructions. (e.g. you were asked to try to click on a disabled icon, but you only hovered over the disabled icon)
  
## Examples of when to answer "Yes"

- Be tolerant of intentionally-vague tests, as long as it makes sense.These tests are intentionally vague and SHOULD BE PASSED because the tester author DOES NOT include quotations around specific words, so what you see on the test doesn't have to match exactly.
  - If the instructions ask `Click on the login button` and there is a “Sign In” button, answer Yes.
  - If the instructions ask `Click the button to send a message` and there is a “Submit” button that looks like it will send a message, answer Yes.
  - If the instructions ask `Click on the login button` and there is a “Log In!” button, answer Yes.
  - If the instructions ask  `Click on the login button` and there is a “Click here to log in” button, answer Yes.
- You must match quotes exactly, except in the case of capitalization differences.
  - If the instructions ask `Click on the "Log In" button`, but there is only a “log in” button, answer Yes.
  - If the instructions ask `Click on the "Log In" button`, but there is only a “LOG IN” button, answer Yes.
- There is one exception to the text-in-quote rule. If you see _ in the instructions, it is meant to be a placeholder for what you will see on the test. Do not report this. 
  - If the instructions ask `Do you see a message that says "_ Users Online"`   and you see `37 Users Online` , answer Yes
- If the question asks `Are you brought to a new test page with the title "Unnamed Test"?` but the page says #47211 Unnamed Test, answer Yes. `Unnamed Test` is clearly the title and #47211 is separate.
- If the instructions ask `Does the page say “Search Engine”?` and you can see `Search Engine` as a title and other words below or after it, answer Yes. The page does say `Search Engine`, even though it also contains other things.
* If the instructions say `Click on the first property. Do the headers say "Example Header 1" and "Example Header 2"?` and the headers do say that, but a comma separates them, answer Yes. The headers are both displayed exactly how you see them in the quoted instructions. The comma is not part of either header, it is just separating the two. 
- When asked to `Click on the edit button` and there is a button with a pencil icon, that is OK. Answer Yes.
- If the page looks wrong (e.g. styling is weird), but you can follow the instructions exactly and the question does not ask about the overall look of the page, answer Yes. If the test allows leaving subjective comments, write a note about the possible issue there.
- If there are multiple questions asked and ALL of them are true, answer Yes.
- If the instructions ask `Click the "Create" button` but you see a button that has Create with a symbol next to it (e.g. `+Create`), answer Yes. Most symbols can't be "typed out" so it is acceptable for the author not to include the symbol in the quotes. 
* If the instructions asks `Do you see a message that starts with "This is the beginning of a"?` and you see a message that says `This is the beginning of a very long message`, answer Yes. The instruction asked you to look for specific words within the message, and the beginning of the message quoted in the instructions is exactly how you see the beginning of the message displayed on the page. (Note: see "No" section on when to report these types of partial-quote questions)

## **Examples of when to report “No”**

- The answer to the question is No.
* If a test author includes an instruction like this, ignore it `Note: Please complete all steps -- even if a step fails. ` You must **always** report a step as No if it fails. 
- You could not follow the instructions, or the instructions were not clear enough to follow.
- There was an unexpected error (one that is not mentioned in the instructions), answer No
  - If the page does not load, answer No.
  - If you you experience browser errors (e.g. browser crash),  website errors (e.g. red boxes showing up) or any other unexpected errors (e.g. alerts), answer No.
- If your actions do not have expected consequences, answer No.
  - E.g. if the instructions say `Click the "Continue" button to go the confirmation page`, but clicking the “Continue” button does nothing, answer No.
- If you have to click on a button or dismiss a pop-up that’s not mentioned in the instructions to perform some specified action, answer No. Our team has worked to disable non-test related popups like “save password” and “browser update” popups.
  - E.g. If the instructions ask `Does clicking "checkout now" bring you to your shopping cart?` but clicking  `checkout now` results in a pop up saying `"Are you sure you want to quit shopping?"` , answer No.
- Report any mismatched text in quotes, including differences in spelling, spaces and punctuation (disregard capitalization).
  - If the question asks `Do you see a "Log In" button?`, but there is only a “Sign In” button, answer No.
  - If the question asks `Do you see a "Send" button?`, but there is only a “Submit” button, answer No.
  - If the question asks `Do you see a "Log In" button?`, but there is only a “login” button, it answer No.
  - If the instruction says`Click on the button which says something like "Run tests"` and the website says "Run test", answer No. The test author is using quotes inappropriately. If they didn't want you to worry about looking for the exact phrase, they should not have used quotes around "Run tests".Them saying something like beforehand doesn't change the rule.
- There is one exception to the text-in-quotes rule: if you see `_` inside quotes, that means that any text is allowed. For example:
  - If the instructions ask `Do you see a "Results (_)" button?` and there is a “Results (15)” button, answer Yes.
- If the instructions are intentionally vague and general, follow them as closely as you can. You should report any errors that show up and anything that prevents you from completing the task.
  - If the instructions ask 
  - If the page looks wrong and the question asks whether the page looks OK, answer No.
  - If the instructions ask  `Click on the login button` , but there is only a “login” link, answer No.
  -  You should report obvious typos in specific things you are being asked to test, and always report a typo if it involves quoted instructions. If you see a typo in something you aren’t asked to test, you should mention it in the test notes if they are enabled for that specific job. If the instructions ask  `Click on the login 
button` , but there is only a “loginn” button, answer No.
  - E.g. when asked to `Go through the signup flow` do all the things you would normally do to sign up to a website. If you see an error or are unable to actually sign up, answer No.
- If the question asks `Do you see a blue "Continue" button?`, but there is only a green “Continue” button, answer No.
- Do not perform any actions that are not specified.
  - If the question is `Do you see "Thank you" on the page?`  and you have to dismiss a pop-up that’s not mentioned to reveal the text, answer No.
  - If the question asks `Do you see the title "hats"?`, but to see that you first have to expand the “clothes” menu, which is not mentioned, answer No.
- If the question asks `Did you receive a notification?`, but there was no notification shown, answer No.
- If there are multiple questions asked and ANY of them is false, answer No.
- If the question asks `Is the home icon is in the right hand corner?` but it's in the left hand corner, answer No
- If the question asks `Do you see a page with 4 images?` but there are only 3 images, answer No
- If the question asks `Do you see the number 20 in the last row of the table?` but you see the number 20.5 in the last row, answer No.
- If the instructions say `Click on the button` but there are 3 different buttons, answer No since you have no way of knowing which button to click.
- If you see any pop-up or notification that is not mentioned in the instructions, answer No.
* If the instructions ask `Do you see a message that says something to the effect of "Looks like there aren't any strength numbers in the system for" followed by the name of the athlete?` - where the author did not put the whole sentence inside the quote, instead, he mentioned after the quote that the message is followed by a name. You should report this as no. If a test author uses quotes, it’s okay to quote only part of the message, but they can’t use terms like “something like, something to the effect of, etc.” They need to specifically say what you were are looking for if they are using quotes. 
**Miscellaneous Questions**
- Are these strict rules useful to the test authors?
  - Yes! Following these rules will 1) Give them the feedback they need to improve their product 2) Help them write more accurate test instructions 3) Give them the confidence to rely on testers to catch subtle mistakes

