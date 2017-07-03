
Our test guide has some pretty strict rules! Here are a few scenarios you might find yourself in, along with what you should do. Of course this doesn't cover everything you may encounter, but hopefully these examples provide enough information that you can apply these concepts next time you're confused about what to do.

### Examples of when your work will be rejected
- You answered a question with "yes" that should have been answered with "No"
- You answered a question with "No" that should have been answered with "Yes"
- You don't follow test instructions. (e.g. you were asked to try to click on a disabled icon, but you only hovered over the disabled icon)


### Examples of when you will be permanently banned 
- You leave a rude comment
- You leave a comment that includes ‘jokes’ or sarcastic comments
- You leave a comment that is not in English 
- You are caught cheating 
- Inappropriate forum behavior. See forum code of conduct: https://forum.rainforestqa.com/t/forum-code-of-conduct/28


# RULE 1 of 3: Pay close attention to the whole step:
## Examples of when to answer "Yes"
- You personally understand the instructions, but they are complicated, and you are worried that other testers might get confused. You must click YES, but you can click ‘Suggest Improvement’, select `These instructions are hard to understand` and leave a comment explaining to the user that some testers may not understand. Be sure to be polite and courteous. 

Example:
The test instructions ask you to click the hamburger menu in the top left. YOU know what a hamburger menu is, but you are concerned that some testers might not. You must click yes, but you can leave a comment. 

Good Comment:
Category: These instructions are hard to understand

Details: Some testers might not know what a ‘hamburger menu’ is. You might want to explain this more


- Instructions say `Enter the email address "nobody@there.com" and password "123456". Are you able to log in?` The instructions don’t specifically tell me to log in through. 
  - Because you are asked  `are you able to log in?` (like above), this implies you must do something after typing in the username and password. You have to try logging in order to answer the question, so you should do whatever is reasonable to log in. In this case you should answer Yes if the login works.

## Examples of when to report “No”
- The answer to the question is No.
  
- If you encounter an error, answer No
  - If the page does not load, answer No.
  - If you experience browser errors (e.g. browser crash), website errors (e.g. red boxes showing up) or any other errors, answer No.
  
- If a test author includes an instruction like this:  `Note: Please complete all steps -- even if a step fails.` you must ignore the instruction and report NO if you see an error, or cannot proceed. You must always report a step as No if the answer to the question is no, no matter what you are asked by the user. Leave a comment that explains why you are failing. Rainforest will let the user know that you are not permitted to proceed.
    
- If your actions do not have the expected consequences, answer No.
  - E.g. if the instructions say `Click the "Continue" button to go the confirmation page`, but clicking the “Continue” button does nothing, answer No.
    
- If the page looks wrong and the question asks whether the page looks OK, answer No. 
  
- If the question asks `Do you see a blue "Continue" button?`, but there is only a green “Continue” button, answer No. If the user didn’t care about the specific color they wouldn’t include it in the instructions.
  
- If the question asks `Do you see the title "hats"?`, but to see that you first have to expand the “clothes” menu, which is not mentioned, answer No.


- If the question asks `Did you receive a notification?`, but there was no notification shown, answer No.


- If there are multiple questions asked and ANY of them is false, answer No and explain the issue. 


- If the question asks `Is the home icon in the right hand corner?` but it's in the left hand corner, answer No. 
  
- If the question asks `Do you see a page with 4 images?` but there are only 3 images, answer No.
  
- If the question asks `Do you see the number 20 in the last row of the table?` but you see the number 20.5 in the last row, answer No.
  
- If the instructions say `Click on the button` but there are 3 different buttons, answer No since you have no way of knowing which button to click. 
  
- If the instructions say `Fill out the "name" field with "Jazmin"` but the form has two `name` fields, answer No. It’s impossible for you to know which `name` field they want you to use.


- Instructions say `Enter the email address "nobody@there.com" and password "123456". Are you` `logged in``?` The instructions don’t specifically tell me to log in through. 
  - The question asks `are you logged in?` (not `are you able to login?` ) you should answer "No" without trying to log in. In this case the question doesn’t ask if you can try to sign, just if you are signed in, and you shouldn't do something you were not asked to.

### **Additional Info**

**Links/Buttons/Icons**
A link is something that takes you to another location whether it be a new page, new tab, new window, etc. The only difference between a button and a link is that a button is a GUI element (e.g. is enclosed in a border, unlike a hyperlink.) For testing purposes, treat buttons and links the same — if you click on it and it takes you to a new location, it is a link. If someone tells you to click on the button, but it looks like an icon to you, click it. If it takes you somewhere it's a button, and therefore a link.
So just to emphasize it further, for testing purposes button=link=icon as long as it's clickable and takes you to a new location. If an instruction tells you to click on the "Go" link and you only see a "Go" button, do NOT report it unless there is an actual problem that needs to be reported (e.g. the link/button/icon doesn't take you anywhere, you get an error message, etc.) Hopefully this clears up further confusion when testing!