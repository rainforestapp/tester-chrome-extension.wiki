# Rule 3 of 3: Rules for Pop-Ups:
## Examples of when to answer "Yes"
- If you log into a customer’s website and you get a pop up asking if you want Chrome to save your password, do NOT report this.


- If a test author includes an instruction at the beginning to close any pop-ups you encounter during testing, this counts as them mentioning any pop-up you might encounter. Do NOT report pop-ups you encounter after a test author says this, UNLESS it is an error message. If you encounter an error message in pop-up format, you need to report this no matter what. 


- You are testing for Best Company Ever and the test step tells you to ignore all ad popups that you see. You encounter a pop-up asking, “Do you want to subscribe to weekly email updates from Best Company Ever?”. The test author told you to expect random popups so you must click YES and proceed.

## Examples of when to report “No”
- If a test author includes an instruction at the beginning to close any pop-ups you encounter during testing, this counts as them mentioning any pop-up you might encounter. If you encounter an error message in pop-up format, you need to report this no matter what. It does not matter if you were asked to report popups. You must report all errors. 


- You are testing for Best Company Ever and the test step tells you to ignore all ad popups that you see. You encounter a pop-up that says, “ERROR: low short term memory”. The test author told you to expect random popups, but this is an error message. You must ALWAYS report errors no matter what you are asked to do by the user. You must click NO.


- If you are testing for Best Company Ever and encounter a pop-up asking, “Do you want to subscribe to weekly email updates from Best Company Ever?”. The test author never mentioned encountering this pop-up in the instructions, you need to report it.

### Additional Info

**Links/Buttons/Icons **A link is something that takes you to another location whether it be a new page, new tab, new window, etc. The only difference between a button and a link is that a button is a GUI element (e.g. is enclosed in a border, unlike a hyperlink.) For testing purposes, treat buttons and links the same — if you click on it and it takes you to a new location, it is a link. If someone tells you to click on the button, but it looks like an icon to you, click it. If it takes you somewhere it's a button, and therefore a link. So just to emphasize it further, for testing purposes button=link=icon as long as it's clickable and takes you to a new location. If an instruction tells you to click on the "Go" link and you only see a "Go" button, do NOT report it unless there is an actual problem that needs to be reported (e.g. the link/button/icon doesn't take you anywhere, you get an error message, etc.) Hopefully this clears up further confusion when testing!
