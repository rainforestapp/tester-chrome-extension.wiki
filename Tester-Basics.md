This article will recap some of the basics about being a tester at Rainforest, as well as explain how to approach common human-computer interactions when testing (e.g. adjusting browser size, searching for results, etc). Remember, this article is a supplement to our rules, not a replacement. 

### Tester Role Overview

Below you will find a general overview of your role as a Rainforest tester, when your work will be rejected, and what behaviors could result in a ban from Rainforest. You will also find a link to our [Glossary of Terms](https://github.com/rainforestapp/tester-chrome-extension/wiki/Glossary) where you can find definitions of common testing terms our customers use. 

### Your Role as a Rainforest Tester


- When doing jobs, your role is to follow the rules laid out by Rainforest (etc.) and report anything that seems suspicious, e.g. clients asking you to do things that go against the rules or violate security principles
- Do not worry whether failing a test will make a customer unhappy. The only thing you should worry about is whether your answer is correct or not, and that you keep up-to-date with the knowledge we provide in order to improve testing for customers.
- Do not worry about whether the answer is useful to the customer. If the answer is correct, it is useful to the customer.
- Do not worry about providing the same result many times to one customer. It is the customer’s job to decide whether the issues you uncover are worth fixing or not. Your job is to understand and answer their question with 100% accuracy.
- Do not make a judgement call to pass a test you are uncertain of. It is better to fail a test you are uncertain of than to pass a test you should fail. If you pass a test that you should fail, your work will be rejected.
When your work will be rejected 


- If you answered a question with YES that should have been answered with NO
- If you answered a question with NO  that should have been answered with YES
- If you fail a step because you’re worried about how other testers will interpret it, even though you have all the information you need to complete it.
- If you venture into other sections of the app or site not mentioned by the test author OR related to the test case you’re working on, when the instructions are clear. 
- If you don’t hover over previous steps to look for information previously offered by the test author. You can always write down the information for future reference, or hover over past steps to get the information
- If you don’t follow test instructions, e.g. you are asked to click on a disabled icon, but you only hover over it
- If you claim to not have been offered this information by Rainforest
- If you have the ability to verify sensitive information before continuing, but don’t take the opportunity to do so (e.g. If there is an eye icon that lets you reveal a password you just entered, but you don’t use it to verify the password was entered correctly)


### Reasons you will be banned from Rainforest


- You leave a rude comment
- You leave a comment that includes ‘jokes’ or sarcasm within bug reports or suggested improvements.
- You leave a comment that is not in English
- You are caught cheating
- Inappropriate forum behavior. 

### Education, terms and more

We have a glossary of testing terms, vocabulary used by clients and Rainforest to describe interfaces and more. You can check it out here Glossary of Testing Terms Used by Customers 


### Common Computer Interactions & RF Testing 

There are many common computer interactions that we may not specifically cover in our testing rules, but are still important for you to understand within the context of Rainforest testing. Below we’ve compiled a few of these interactions that you’ll likely come across when completing jobs. 

### Zooming & Adjusting Browser Size

Sometimes you might need to zoom in/out or adjust your browser size within the VM in order to see the information on your screen. That’s completely okay! Please zoom in/out or adjust the size of your browser as needed, even if it’s not specifically mentioned in the test instructions. 


### Sort & Filter Operations

While these two operations may seem the same at first glance, they are very different. Sorting search results simply re-ranks the listed items according to the attribute you’ve selected (e.g. lowest to highest price or customer rating). Same search results, different order. Filtering results, however, reduces the number of results displayed, narrowed down by the attribute(s) you’ve selected.


### Using Various Search Functions

There are a few different ways to search through a page for information. Please keep in mind that if a client has specified one of the ways below, you must use that specific method to search.

### Search Bars
There are a few different ways you could interact with a search bar, depending on how it has been designed. Since it’s not possible to know how every search bar was designed, if the instructions do not say, please do whatever you feel is reasonable in order to successfully interact with the search bar. A few different ways you may see:

  
  - There is a “search” button next to the field where you type what you’re looking for, and you must hit this in order to search for the results. 
  - Hitting “enter” on your keyboard will enable the search.
  - Once you’ve finished typing, the applicable results appear, even if you didn’t have to hit “enter” of there was no button to press. 
  - Clicking your mouse after you’re done typing will enable the search.


### ctrl+f
If the client has asked you to locate something on the page, you are able to search using the ctrl+f option, unless the instructions specifically ask you to use another method such as scrolling through the page or using the search bar. 

Windows:

1. Hold the ctrl button on your keyboard
2. Type “f” on your keyboard
3. Type the words you’re looking for within the search bar 

mac OS:

1. Hold the command button on your keyboard
2. Type “f” on your keyboard
3. Type the words you’re looking for within the search bar 
  
  

### Scrolling to find info you need
You can also manually scroll through the page to find what it is you’re looking for. This is not the most efficient way, so if the client hasn’t specified how to search it may be best to ctrl+f if you can.


### Manually Type vs. Copy Paste 

When the test author specifically instructs testers to "type” something (or “start typing” something), testers should manually enter this information as instructed, because the test author may not want the tester to use copy+paste in this instance. Testers may use copy+paste if the instructions do not specify how details are to be entered. 


### Checkboxes

 The default state of online forms varies and is sometimes unpredictable. If instructions say to check/select/click on a box, but the box is already selected, continue with the test without changing the state of the box (i.e. assume that the test author wants the box to be checked before moving on with the test flow). Leave a note to the test author via "suggest improvement", choose "The action you want me to do is not fully described",  and add a comment like the following: "The box was already checked so I didn't uncheck it. It will be very helpful if you could clarify if this should be on or off”

However, if the instructions specifically mention something like "select or check a checkbox (whether it's already checked or not)", then follow the instructions and change the state of the box. Apply the same rule if the instructions tell you to uncheck/unselect a box, but it is already unchecked/unselected.


### Screenshots in Instructions 

Sometimes customers will include a screenshot in their instructions, and they might ask you to compare the screenshot to what you see in the application itself. If the author asks "does the page look like the screenshot" or along those words, the page does not have to match exactly. Customers should be specific when they want exact items to match, otherwise it's more of a guide.


### Password forms

You can copy and paste the details for username and password into the fields as long as the instructions don’t specify to type.

Whether you type or do copy + paste, always do your best to ensure that the details are entered in correctly to the appropriate field. If the password form has a feature that allows you to check that the password was entered correctly before moving forward (such as an eye icon) you should use that. Your work will be rejected if the password was entered incorrectly and you didn’t take advantage of said feature.

**Please keep in mind that if there is an error during login (incorrect details, account not found etc) you are not able to retry logging in.** 


![](https://www.cssauthor.com/wp-content/uploads/2017/03/Basic-Login-Form-using-Bootstrap.jpg)




### Captchas

Captcha is a program or system intended to distinguish human from machine input, typically as a way of thwarting spam and automated extraction of data from websites. Captchas, especially those you will find via Google properties, are not something that the client can control. You must follow the instructions outlined in the Captcha in order to proceed with testing. 

Here are some examples of captcha you may encounter:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_003D6F42625E2FB9C09B94BC8E14A23ECA5308E9312FF15D095C39FEB0A7F2F8_1534350351671_captcha.png)

![](https://d2mxuefqeaa7sj.cloudfront.net/s_003D6F42625E2FB9C09B94BC8E14A23ECA5308E9312FF15D095C39FEB0A7F2F8_1534350406989_notarobot.jpeg)

![](https://d2mxuefqeaa7sj.cloudfront.net/s_003D6F42625E2FB9C09B94BC8E14A23ECA5308E9312FF15D095C39FEB0A7F2F8_1534350550281_streetsign.png)




### Email, social and sharing links

A list of icons similar to this is typically used for sharing content onto your social media page. Simply click the icon for the appropriate social media platform and click the “share” button. Please remember that you should not enter any personal data when completing jobs for Rainforest! If the instructions ask to test sharing they should provide details. 

![](https://warfareplugins.com/wp-content/uploads/supported-social-networks.jpg)


The picture above describes some of the most popular social sharing networks in the USA that you should know: 

- Google Plus
- Twitter
- Pinterest
- Facebook
- LinkedIn
- WhatsApp
- StumbleUpon
- tumblr
- Reddit
- Yplan
- Pocket
- Buffer
- (Email) 
