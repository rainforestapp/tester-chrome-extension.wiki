# Rule 3 of 3: Rules for Pop-Ups:
## Examples of when to answer "Yes"
- If you log into a customer’s website and you get a pop up asking if you want Chrome to save your password, do NOT report this.


- If a test author includes an instruction at the beginning to close any pop-ups you encounter during testing, this counts as them mentioning any pop-up you might encounter. Do NOT report pop-ups you encounter after a test author says this, UNLESS it is an error message. If you encounter an error message in pop-up format, you need to report this no matter what. 


- You are testing for Best Company Ever and the test step tells you to ignore all ad popups that you see. You encounter a pop-up asking, “Do you want to subscribe to weekly email updates from Best Company Ever?”. The test author told you to expect random popups so you must click YES and proceed.


* If you encounter a chat pop-up or window, don't report this as "No" unless the chat box interferes with the test. 

## Examples of when to report “No”
- If a test author includes an instruction at the beginning to close any pop-ups you encounter during testing, this counts as them mentioning any pop-up you might encounter. If you encounter an error message in pop-up format, you need to report this no matter what. It does not matter if you were asked to report popups. You must report all errors. 


- You are testing for Best Company Ever and the test step tells you to ignore all ad popups that you see. You encounter a pop-up that says, “ERROR: low short term memory”. The test author told you to expect random popups, but this is an error message. You must ALWAYS report errors no matter what you are asked to do by the user. You must click NO.


- If you are testing for Best Company Ever and encounter a pop-up asking, “Do you want to subscribe to weekly email updates from Best Company Ever?”. The test author never mentioned encountering this pop-up in the instructions, you need to report it.

### Additional Info

**Links/Buttons/Icons** A link is something that takes you to another location whether it be a new page, new tab, new window, etc. The only difference between a button and a link is that a button is a GUI element (e.g. is enclosed in a border, unlike a hyperlink.) For testing purposes, treat buttons and links the same — if you click on it and it takes you to a new location, it is a link. If someone tells you to click on the button, but it looks like an icon to you, click it. If it takes you somewhere it's a button, and therefore a link. So just to emphasize it further, for testing purposes button=link=icon as long as it's clickable and takes you to a new location. If an instruction tells you to click on the "Go" link and you only see a "Go" button, do NOT report it unless there is an actual problem that needs to be reported (e.g. the link/button/icon doesn't take you anywhere, you get an error message, etc.) Hopefully this clears up further confusion when testing!

### Rule 3 Questions 

1. "Ignore Browser update pop up , it has nothing to do with the website testing"

    a. You should follow this instruction as clearly stated in the rules. Pop-ups related to things like browser updates should be ignored. 
2. When a pop up appears at the beginning of the test, or something that affects the operation but that is something simple, that if we close it we can advance, we could leave a note and close the pop up and continue, thus we could continue our work and you see the cause
  
    a. If the user doesn’t say to ignore the popups, they should be reported. If the user says to ignore it, you can close and move ahead.
3. 1) When we are questioned about whether there is a notification addressing a process, but sometimes the notification appears in a very short time so we do not have time to see the contents of the text contained in the notification, while the instructions are not explained that the notification will appear in the reply Quite short. Do we have to answer NO because we are not sure whether the notification that appears in such a short time is the intended.

    a.  If you are told to look for a notification and then see one, say YES, even if you didn’t have time to read the text. This is a great time to use comments to let the user know that the notification flashes by quickly, and it’s hard to read the full content.
4. What should we do if we encountered App update like in Android or farm device while no info to warn about it in the instruction?

    a. Do NOT report popups related system, software, hardware, browser updates, etc.
5. the only question is if the pop ups sometimes need a long time to appears and there is no mention to wait for it, some testers may fail the test because of it, and then what should we do? I used to wait every pop ups until it appears (no matter it mentioned to wait or not)

    a. If the mentioned pop up doesn’t appear, you should report “No.”
6. Sometimes browser gives warnings about "A web page is slowing down the browser" in yellow (FireFox, but similar for other browsers). It usually goes away when waiting long enough. Should it to be treated as a browser Warning popup to ignore or a browser Error popup to be reported?

    a. This counts as a system popup meant to give information, not an error report exactly. It should be ignored.
7. Should we report Pop-Ups that are not browser related but are not related to the client's app/website as well such as Adobe Reader, Powerpoint, Word pop-ups?

    a. No. Only report pop ups related to the customer’s app or error pop ups 
8. What if the step says to ignore an error popup? Does the step override the rule?

    a. You must ALWAYS report an error popup as “No.” The rules reigns supreme. 
9. There are pop-ups that don't prevent a tester from performing the instruction such as a pop-up that disappears by itself or a pop-up that appears at the bottom right of the page such as newsletter and chat pop-up window. Can this be clarified?

    a. If you’re not told to expect a popup, you should report it.
10. Sometimes test authors ask us to ignore specific error pop-ups. For instance, on a login step where login works even though an error popup is briefly shown. Do we report this error popup even though the TA explicitly asks us to ignore it?

    a. You must ALWAYS report an error popup as “No.” The rules reigns supreme. 
11. What counts as a pop up? What doesn’t?

    a. A pop up is usually an offer or some kind of information from the site that usually displays as a modal, covering some part of the screen. It may or may not block the view you need to continue testing, but it usually blocks something. If you are not told about these pop ups, you should report them.

    In-app confirmation messages that appear to confirm that a process worked successfully, do not count as popups. You may see these messages after you save something, enter data, etc. You do not have to fail the test if a confirmation message appears.