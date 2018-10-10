_**Note:** We reserve the right to update some of our instructions to reflect changes in how our application works as we build new features for clients. We will always endeavor to announce them in due course on the tester portal and forum. It is your responsibility to keep up to date with these changes as they happen before you submit a support ticket._

# Rule 1 of 3: Pay Close Attention to the Whole Step
Think back to when you were in school - teachers probably advised you not to rush to an answer halfway through reading the instructions and questions. This rule is very similar to that. Never assume that you know what the instructions say, even if you’ve encountered a job from the same client before - the client may have updated the instructions, their testing environment, and more.

**Note:** We refer to the a step as containing an **action** and **question**, and both form the **step instructions**.

**What the rule means for you:** You must carefully read both the instruction and question before you start. Don’t rush to execute, because it’s not always possible or advisable to go back in a test environment; you might bump into errors or influence the test environment the wrong way, thus distorting results.

**What clients want:**
* Generally, they don’t want you to rush through instructions and steps or do something other than what you were told because it disrupts the entire point of the testing process.
* Sometimes actions may differ slightly from what you see in the testing environment because companies update their software all the time, and subtle changes aren’t instantly reflected across all of the client’s test cases. Anecdotally, we know clients want testers to focus on the question asked and whether you can confirm it (and let them know if a button has changed location compared to what the instructions say, for example).

## How to Apply This Rule
* While it’s important you follow the instructions, there is an emphasis on the **question** asked because it’s designed to check that functionality you are testing works. 
* Make sure **you** understand what you should do, and the question you are asked to confirm. Think about the instructions and the question you need to answer every step of the way.
* Only click YES if **you** fully understand the instructions and the question, if you followed them exactly, and if the answer to the question is YES. Otherwise, click NO.
* If the test author asks you to remember some information for a future step, make sure to do so. **You can always hover over previous step numbers and see the instructions again**, and must make use of this functionality. If you weren't explicitly told to remember, and all the information needed was offered upfront in a previous step instruction that can be hovered over, you shouldn’t fail the step.   
* **Conditional steps:** if test author forces you to answer Yes and agree to **skip several steps** without executing them in order to reach a later one, e.g. “Answer YES to questions 5-9 and start working from 10” (see example) you should fail these immediately and also send a support ticket via ‘Get Help’ using the category ‘Other’. Answer No, politely explain this is against Rainforest testing rules, and remember to let us know via a support ticket.
Note: it is fine to go from one step to the next but **not for more, and certainly not for many**. E.g. “You may or may not see a certain message display on this step. Click yes to continue to the next step if you do.” is fine. 

## When to use Suggest Improvement
You may use Suggest Improvement if you have something to add that you think will help the test author write a better test or change something about their app. While we recommend the use of Suggest Improvement in certain situations, it is not required. If you choose not to use SI, follow the instruction to the best of your ability and answer Yes or No accordingly.

See our documentation on general guidelines on [when to use Suggest Improvement (SI)](https://github.com/rainforestapp/tester-chrome-extension/wiki/Suggest-Improvement---Examples) and how to leave helpful comments. Please see Rules 2 & 3 for information on how to apply SI to situations involving quotes and pop-ups. 

### Supporting Examples: Check out our [Rule 1 Supporting Examples](https://github.com/rainforestapp/tester-chrome-extension/wiki/Rule-1-Supporting-Examples) for helpful examples of how this rule should be applied.
 
# Rule 2 of 3: Pay Close Attention to Quotes & Placeholders 
Quotes are used to indicate specific text or values to look out for, and Placeholders stand in for variable text that will populate in the app you’re testing. This is a very important rule, especially when it comes to exact matches. Some functionality may simply not work if certain criteria aren’t met.

**What clients want:** With minor exceptions, it means the test author wants you to check that the text or values within quotes appears exactly as such in the app or that a certain value may be present in the app that they can’t specify exactly, so they will use a placeholder.

**What this means for you:** You must understand that words in quotes need to be matched exactly to the client’s specification, with minor exceptions (e.g. capitalization differences and where automatic number formatting comes in, as described later), and that placeholders can be placed both inside and outside quotes. You should also know that this is one of the hardest rules to enforce, and that human error may be present through typos, unfinished quotes, or other types of placeholders used. For that, we added several examples below. 

## Important notes
**What clients see in Rainforest (that you should know about)**
* Rainforest does not currently have a way for clients to highlight text only in order to draw a tester’s attention to it (e.g. without having to match it exactly). You may see some test authors use all caps or asterisks to draw attention to certain buttons or elements. **Asterisks and all caps are acceptable usage, fall outside of the quotes rule, and should not be considered quotes.** See our explanation for what constitutes a quote below. 
* Rainforest formatting turns multiple spaces and line breaks into a single space. If the client asks you to match something with special formatting, they are advised to provide a screenshot for guidance as this is not possible from our step instructions. 

**How we advise clients to write tests:**
* To stay consistent in their use of double quotation marks or underscores as placeholders, but a few exceptions may still come through due to the unpredictable nature of test writing. If the rest of the step instructions give you enough context to understand that the client means a placeholder even though they’re not using the given examples, you should not fail their test.
* To only use quotes if it’s absolutely necessary for their step, and avoid using them if they’re not critical to the outcome of the test.
* To not confuse testers if what they really want is to draw attention to a word or element on the page, rather than get an exact match for it. 
* To be careful about the language they use (e.g. “a couple” means two - not several items, even though in informal speech this is often ignored)
* To provide screenshots and call out the need for an exact screenshot match if there’s specific formatting on the page they want testers to verify (that our step instructions can’t render).

**How you may see quotes and placeholders formatted:**
* The quotes may be formatted with single or double quotation marks (“like this” or ‘like this’) or the character for grave accent (`like this`) - the same rule will apply. **Mixed quotes (‘like this”) may be typos, but you should assume the intent was to quote the text and match it.** In that particular scenario, you could also use the optional Suggest Improvement under “I see an additional problem that is not asked as part of the question” to ask the test author to clarify their intent. 
* Customers can use _ in the instructions as a placeholder for a variable you will see in the app being tested. The _ placeholder can be used inside or outside of quotes, as well as for an unlimited amount of letters, words, numbers, special characters, etc. In addition, the customer may use a single underscore (like _ ) or multiple underscores stringed together (like _____ ) to represent one single placeholder, to ensure this is visible.
* We also recommend that customers don't use placeholders other than _ but few other varieties do occasionally escape and are impossible to monitor. If they are clear in the instructions that they will be using another symbol  (e.g. “X where X is a number”,  [], etc.) as a placeholder instead of, or in addition to _ this should still be considered acceptable both inside and outside of quotes, and **is not a reason to fail the test as the instructions are clear.**

## How to apply this rule - General Principles
* **Inside quotes** = text or values must be matched exactly, even if you think there’s a typo inside. You must check that all relevant aspects (spelling, words, or punctuation) of the quoted text match what you see on the page.
* **Outside quotes** = don’t worry about exact matches. Do your best to execute the instructions and answer the question. Use SI (optional) to leave a note explaining discrepancies or leave other helpful suggestions. If what is on screen very closely resembles what is in the instructions, answer the question as best you can, and leave a SI to let the author know about the difference if, for example: 
* * Instructions ask you to check for the name Eric, and you see Erica on the page
* * Instructions ask you to check for something in singular, and the page shows it as plural
* * Instructions ask you to look for Mr. Mountbatten and you see Mrs. Mountbatten
Instructions ask you to select All 14 features but you see 15 (“all” suggests some later got added and the test wasn’t updated)
* * Instructions say the login button is on the right but the same login button is on the left
* **Unfinished quotes (see next section)**, answer as best you can, and leave a SI.
* **Typos (see next section)**: 
* * Inside quotes: assume that’s what the test author wants, as mentioned.
* * Outside quotes: the SI category “I see an additional problem that is not asked as part of the question is best” - and remember that SI is optional.

## Special cases
As mentioned, this is one of the rules that’s very easy to get wrong, despite the guidelines we offer. These are some situations that require special attention.

**Text in quotes to describe Images, Icons or other Graphics:** it may be best to use the SI category **I see an additional problem that is not asked as part of the question.** Explain that in this particular circumstance, it would be best not to use quotes since the quoted object isn’t textual, and therefore can’t be matched exactly, and then move on with your test. Here are some examples of situations where you’d want to apply this logic:
* The instructions tell you to _Look for the "pencil" icon_, but you see an icon that looks like a pencil instead of the word “pencil” or _Click on the "save" button_ but the button is a floppy disk icon with no text. Our glossary of testing terms includes common icons used in interfaces.  **→ Answer YES and leave a SI to let the author know it’s better to describe the icon and where to find it, since it’s not a word that appears on the page.**
* The instructions say _Look for the "Rainforest" logo_, but you see a single logo and there’s no “Rainforest” text on it.  **→ Answer YES, assuming and leave a SI to let the author know that you assume it’s what they want but it’s better to describe the icon and where to find it, since it’s not a word that appears on the page.**
* The instructions say _Do you see the text "Welcome" in "ITALICS" on the page?_ You do see the word “Welcome” in italics but are confused about the second part. Assuming the word is exactly as described in quotes, **→ Answer YES and leave a SI to let the author know the formatting doesn’t have to be in quotes, if what they really care about is “Welcome”. They may want to consider removing quotes from less important things that won’t be an actual textual match, like ITALICS.** 

**Incomplete quotation marks (i.e. started a quote but didn’t close it):** ignore matching since the quotes are incomplete, and it’s hard or impossible to know where something ends or begins. Answer the question asked to the best of your ability, and leave a comment using the SI category **These instructions are hard to understand.** Explain that the incomplete quote made it hard to understand if you were meant to adhere to the quote rule or not. Here are some examples of situations where you’d want to apply this logic:
* The instructions say _Look for the column header "Draft Due Date in the spreadsheet._
* The instructions ask _Do you see a blue Save’ button?_

**Typos**
* **In the quoted portion:** assume the typo is intended, and do not use Suggest Improvement. Instead, answer Yes or No depending on if there’s an exact match between the quoted typo and what you see within the app.
* **In unquoted text:** you should use the SI category I see an additional problem that is not asked as part of the question. Alert the customer to the typo in the unquoted portion of the instruction or app, and move on with your test. Here are some examples of situations where you’d want to apply this logic:
* * The instructions say _Click the red "Delete" btton._ - remember that the question is asking you to click on a “Delete” button so you should answer the question first and foremost, and leave SI for the typo in ‘btton’
* * The instructions ask you to test a drop-down menu in the navigation bar, but you notice a typo in a separate portion of the app (e.g. the welcome banner).

## Minor exceptions 
**Do not report jobs for differences in capitalization.** This rule has been around since 2016 and your work will be rejected if you do so. If everything is working properly, answer YES and move on with the test.

**Do not report jobs for using the placeholder _ within quoted text.** It’s understood that _ won’t exactly match what you see within the app. If everything is working properly, answer Yes and move on with the test. 

**Do not report jobs when automatic formatting takes place.** There are automatic formatting practices often applied in online applications when entering data such as security numbers, telephone numbers, dates, credit card details, etc (eg. you enter “123456789” and the number formats to “123-456-789”). Some Customers may not take this into account when using quotes in their instructions. If everything is working properly, answer Yes and move on with the test. 

## A note on Suggest Improvement for Quotes and Placeholders
While we recommend the use of SI (and clients welcome it if it’s helpful), it is not required. If you choose not to use SI, follow the instruction to the best of your ability and answer Yes or No accordingly.

### Supporting Examples: Check out our [Rule 2 Supporting Examples](https://github.com/rainforestapp/tester-chrome-extension/wiki/Rule-2-Supporting-Examples) for helpful examples of how this rule should be applied.

# Rule 3 of 3: Categorize & Report Pop-ups & Errors Appropriately
Pop-ups come in different shapes and sizes! Pop-up definition: anything that suddenly appears (text and/or window) and you don’t need to hover over it in order to see it.

**What this rule means for you:** The rule exists to help clients and testers discern between pop-ups that could represent a bug or a defect, and something that is a harmless browser or system notification, or sign of things working as intended in their app. It’s important to differentiate between the types of pop-ups that are out there, as described below.

**What clients want:** 
* Clients are looking for bugs that need fixing: things that prevent their application from working properly. Bugs usually cause the app to crash or give errors.
* Some may be testing explicit pop-up behavior, case in which they will usually let you know or it will be obvious from the instructions and you should follow their guidance. 
* In many cases, they may have more harmless, unrelated pop-ups than they remember to mention in instructions (usually marketing pop-ups). In these cases we do advise them to issue a blanket ‘ignore all pop-ups’ message just to be sure; if you see that, you should only focus on those that may indicate a bug or crash.
* In rare cases, they may ask you to ignore a **specific** kind of error or crash pop-up, e.g. due to a testing environment not behaving exactly in the same way as a real, production environment would. As described below, you should follow the test author’s instructions and ignore specific pop-ups called out but let them know about any others that may indicate their app is not working.
* In exceptionally rare cases, they may ask you to ignore **all** pop-ups, including those that may indicate errors or crashes, and keep answering the questions. If you can still answer the question asked with a YES based on the instructions, keep going. As mentioned in Rule 1, you should be concerned if the client **forces** you to answer yes when the answer should be no. 

## How to Apply This Rule: 
You should classify each pop-up you see into one of the 3 groups below and follow the instructions based on the relevant group that the pop-up belongs to:
1. Pop-ups which indicate there is a bug
2. Pop-ups which don’t indicate a bug
3. Pop-ups which may indicate a bug, but you aren't sure if this is the case

**Here is what you should do in each situation:**

**1. Pop-up which indicates a Bug** - This is a pop-up that includes an ERROR/CRASH notification. Basically, it indicates that something went wrong.
* Always fail a test by reporting No when you encounter an ERROR/CRASH notification that you weren’t specifically instructed to ignore. 
* If the test author instructed you to ignore **a specific type** of ERROR/CRASH pop-up, then you should follow the test author’s instructions and ignore only this specific pop-up. That being said, make sure to report all other ERROR/CRASH pop-ups that weren’t mentioned by the test author.
* If a test author tells you to ignore **all pop-ups**, you should ignore all pop-ups, except ERROR/CRASH notifications. You must always answer No to report ERROR/CRASH notifications not specifically mentioned in the instructions.
* If a test author tells you to ignore **all pop-ups including error pop-ups**, then you should follow the test author’s instructions and ignore all pop-ups, including ERROR/CRASH notifications. In other words, continue with the test and questions until you can’t answer yes anymore. If you do encounter an ERROR/CRASH notification you think the customer really should know about, you should alert them using the “Suggest Improvements” category “There was an unexpected popup in this step”, and then continue with the test **if possible.**

**2. Pop-up which doesn't indicate a bug** - this pop-up indicates an expected system/browser/application behavior. for example - a side chat-box, marketing ad, standard browser question such as “do you want to save this password?”, “do you want to run this file?”, etc.
* Ignore these pop-ups. If they don't disappear and don’t interfere with the flow of the test - take the necessary action to close them so you can move on with your test. Note: This could mean clicking ‘accept’ on something, more often than not, unless specified otherwise by the client (e.g. “Do you want to allow the application to use your location?” - both yes and no would make it go away, unless the author is testing something else and advises you differently. See our educational articles if you are confused).

**3. Pop-ups which may indicate a bug, but you aren't sure if this is the case** -
* If the pop-up doesn’t fall into one of the two other categories (i.e. it’s not an ERROR/CRASH pop-up, and it’s not an expected behavior by the system/browser/application), and you think that there is a slight chance that this pop-up may indicate a bug - then take the most reasonable action to close it, notify the user that you closed it via the “Suggest Improvement” option (click "Suggest Improvement" and choose “There was an unexpected popup in this step" category) and move on with your test.
* If the test author instructed you to ignore/close a specific type of pop-up, then you should follow the instructions and ignore/close it without mentioning it in the "Suggest Improvement”.

## Using Suggest Improvement 
While we recommend the use of Suggest Improvement in some of the above cases, it is not required. If you choose not to use SI, follow the instruction to the best of your ability and answer Yes or No accordingly.

### Supporting Examples: Check out our [Rule 3 Supporting Examples](https://github.com/rainforestapp/tester-chrome-extension/wiki/Rule-3-Supporting-Examples) for helpful examples of how this rule should be applied.