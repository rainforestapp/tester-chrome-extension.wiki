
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

- If the question asks `Is the home icon in the right hand corner?` but it's in the left hand corner, answer Yes and add a Suggest Improvement that the instructions should be updated to reflect the correct location of the icon. 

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

  
- If the question asks `Do you see a page with 4 images?` but there are only 3 images, answer No.
  
- If the question asks `Do you see the number 20 in the last row of the table?` but you see the number 20.5 in the last row, answer No.
  
- If the instructions say `Click on the button` but there are 3 different buttons, answer No since you have no way of knowing which button to click. 
  
- If the instructions say `Fill out the "name" field with "Jazmin"` but the form has two `name` fields, answer No. It’s impossible for you to know which `name` field they want you to use.


- Instructions say `Enter the email address "nobody@there.com" and password "123456". Are you` `logged in``?` The instructions don’t specifically tell me to log in through. 
  - The question asks `are you logged in?` (not `are you able to login?` ) you should answer "No" without trying to log in. In this case the question doesn’t ask if you can try to sign, just if you are signed in, and you shouldn't do something you were not asked to.
* If instruction say to wait for an email for 2 minutes, and it turns out that the email only appears after 5 minutes, you must answer “No.”
* On the example “If the instructions say Fill out the "name" field with "Jazmin" but the form has two name fields, answer No. It’s impossible for you to know which name field they want you to use." --- There are tests wherein this particular instruction has reference to the previous step and tester is able to know which field the author refers to, so perhaps revise the wordings to "If it's impossible for you to know which name field..."?
    a. If the instructions say Fill out the "name" field with "Jazmin" but the form has two name fields and doesn’t specify which to use, answer No. It’s impossible for you to know which name field they want you to use.

### **Additional Info & Questions**

**Links/Buttons/Icons**
A link is something that takes you to another location whether it be a new page, new tab, new window, etc. The only difference between a button and a link is that a button is a GUI element (e.g. is enclosed in a border, unlike a hyperlink.) For testing purposes, treat buttons and links the same — if you click on it and it takes you to a new location, it is a link. If someone tells you to click on the button, but it looks like an icon to you, click it. If it takes you somewhere it's a button, and therefore a link.
So just to emphasize it further, for testing purposes button=link=icon as long as it's clickable and takes you to a new location. If an instruction tells you to click on the "Go" link and you only see a "Go" button, do NOT report it unless there is an actual problem that needs to be reported (e.g. the link/button/icon doesn't take you anywhere, you get an error message, etc.) Hopefully this clears up further confusion when testing!

**Manually Type vs. Copy Paste**
When the test author instructs testers to type something, testers may use copy and paste to achieve this goal. However, keep in mind that this is the tester’s responsibility to double check that everything was pasted correctly, and that no character was dropped (which may happen depanding on connectivity, VM load, and others).
If the instructions specifically say “type (do not paste)” then you must follow the instructions and type everything without using copy/paste.

**Checkboxes**
The default state of online forms vary and is sometimes unpredictable. Because of this, if instructions say to check/select/click on a box, but the box is already selected, continue with the test without changing the state of the box (i.e. assume that the test author wants the box to be checked before moving on with the test flow). Leave a note to the test author via "suggest improvement" (choose "The action you want me to do is not fully described" and add a comment like the following: "the box was already checked so I didn't uncheck it. It will be very helpful to mention in the instructions how you'd like testers to address this situation in the future). That being said, if the instructions specifically mention to "select or check a checkbox (whether it's already checked or not)", then follow the instructions and change the state of the box.
Apply the same rule if the instructions tell you to uncheck/unselect a box, but it is already unchecked/unselected.

### Rule 1 Questions

1. If we get the terminal error and can not to reconnect or restart again, do we have to wait until abandon or close the tab job?
    a. On normal jobs you can usually refresh and get a new terminal. On mobile jobs you can just close the job

2. How should typos and errors in the order of the words in the instructions be reported? Also, mismatches between screenshots, how should we address those?
    a. If you are being asked to matched quoted text, you need to match them exactly, and therefore report “No” if there are typos or out of order words in the text that is supposed to match the quotes. If there aren’t quotes, you don’t need to report “No.” 

3. If they ask you if the page looks like the screenshot, but there are differences between the screenshot and what you are asked to test, report No. 

4. How to determine about 'Good Comment: Category:' on the RULE 1?(it would be nice if there are more example for each 'Good comment:' and 'Category:')
    a. If you would feel comfortable making your comment directly to your boss in a regular office job, then you’re OK. If you feel like saying it directly to someone could POSSIBLY offend them, then just express your comment differently.

5. If the instruction asks to make sure that 'A' is selected, and it is not selected. Should I choose 'A' to proceed to the next step or stop the test?
    a. It sounds like they want you to select “A” if it isn’t already selected, so you should select “A” and proceed with the test. 
 
6. If the instructions say Fill out the "password" field with "*****" but there are two fields 1. enter password 2. confirm password. should we report?
a. Fill out password field, but you can leave a comment that the TA might want to fix the instructions. If the instructions didn’t give you password information but you have to use it to proceed, you need to report “No”

7. if testers meets error like "This machine can't take the screenshot" or "Can't connect to VM" error, and there was sign up process on previous step (testers can't restart the job because they can't sign up twice using same details), what should we do except abandoning the job?
    a. You should abandon the job if you cannot proceed due to a terminal issue.

8. If I mistaken clicking Yes before doing anything on terminal and the job has "not repeatable step" like I mentioned on 2nd question above, what should I do except abandoning job with? I can confirm there is nothing wrong with the website and the answer should be YES. I got this problem once because I clicked it twice. 
    a. Be careful to avoid this, but if you make this mistake you should abandon the job. 

9. If I got any error pages related to *network/browser* issues, can I restart the job to get a new VM? 
    a. Yes. You should request a new VM.

10. If I'm not sure whether I clicked a link or not, and I don't get any expected result, am I allowed to try it again. (It happens frequently with slow VMs)
    a. No. If you click a link and you don’t get the expected result, you need to report “No”.

11.  Same as the 2nd one, if I got login failure, am I allowed try it again. Because sometimes VM fails to paste everything in clipboard, and captures only fragments of it. So obviously login fails. Am I allowed to try login again?
    a. No, if you got a login failure, you need to report “No.” To avoid this, always double check that things have pasted correctly before you answer a step about pasted text. If it didn’t paste correctly, adjust the text accordingly, and proceed. 

12. Can you please give another download example where the instruction is: "Click on Extract button or click on the Download button. Did a file download?" Here the author used the action word "click" instead of "download" so it's more of a specific instruction. As we know, if a tester is testing on chrome browser, the file will be downloaded automatically so he could answer with a 'yes' but on firefox browser, clicking on Extract button will prompt the tester first to open or save the file.
    a. If you know what you’re supposed to do and a download option is visible through the screen you are on, you can pass.