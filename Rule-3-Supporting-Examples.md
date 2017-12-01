
**Examples for group 1: Pop-ups which indicate there is a bug**
* 500 error: https://www.dropbox.com/s/zmg5661qlsmz3ol/server%20error.png?dl=0
* An error message that appears for few seconds and then disappears: https://www.dropbox.com/s/4v97hz3ginq9ur0/failed%20error.JPG?dl=0
* 404 error: https://www.dropbox.com/s/erb0b386lnz1tjy/error%20message.JPG?dl=0
* Chrome crashed: https://www.dropbox.com/s/lceqodz1716x31d/browser%20crashed.jpg?dl=0
* Microsoft Excel external error: https://www.dropbox.com/s/cxcd424572fwnpj/excel%20error.png?dl=0

**Examples for group 2: Pop-ups which don’t indicate a bug**
     
* Side chat box: https://www.dropbox.com/s/1eyiayc810rbkc2/chat%20message.png?dl=0
* Loading: https://www.dropbox.com/s/2k0d9y6tekj5ekh/loading%20popup1.png?dl=0
* Loading: https://www.dropbox.com/s/y4twbktjy92u5lx/loading%20popup2.jpg?dl=0
* Prompt to save password: https://www.dropbox.com/s/areqyeow3bjxce4/save-password.png?dl=0
* Prompt to save credit card: https://www.dropbox.com/s/wlvzg8h3su6c316/save-credit-card.png?dl=0
* A warning popup which doesn’t indicate a bug: https://www.dropbox.com/s/pb24idu2ezedric/A%20valid%20warning%20popup.JPG?dl=0A
* Another warning popup which doesn’t indicate a bug: https://www.dropbox.com/s/uhyu9ssysc0s3zp/A%20valid%20warning%20message.png?dl=0


**Examples for group 3: Pop-ups which may indicate a bug, but you aren't sure if this is the case**
    
* Request to install add-on that wasn’t mentioned in the instructions: https://www.dropbox.com/s/z7ocwo5tnn7fqwt/plugin.png?dl=0
* Confirmation to leave a page: https://www.dropbox.com/s/5ymwgfbq2xr33fn/confirmation%20popup-leaving%20site.png?dl=0
* Hostname conflict: https://www.dropbox.com/s/b8naamlprhoyake/notification-computer%20name%20changed.png?dl=0
* Warning message due to low virtual memory: https://www.dropbox.com/s/673jj2wazh1cosv/warning%20message.png?dl=0
* Page unresponsive: https://www.dropbox.com/s/376vuwkk4ios5gl/page%20unresponsive.jpg?dl=0
* Temporary server issue: https://www.dropbox.com/s/frvweu5qw0t83j3/powerpoint%20temporary%20server%20issue.jpg?dl=0
* Browser run slowly: https://www.dropbox.com/s/mlp8jlgavjeq7a2/script%20causing%20browser%20to%20run%20slowly.PNG?dl=0

Additional examples:

Example 1:
- If you are testing and you see a pop up asking if you want Chrome to save your password -> ignore it, and move on with your test

Example 2:
- The first step includes instructions to close any pop-ups that you see during testing -> RF will work with the customers to change the wording, but until then, assume that the test author instructs you to ignore only the expected pop-ups (i.e. pop-ups that you should already ignore as part of group #2) and you are not expected to ignore error/crash pop-ups.


Example 3:
- As you test you see a pop-up with a warning message that a web page is slowing down the browser (not an error message) with two options: to “wait” or “stop it”. There were no instructions to ignore this pop-up -> Click “wait”, use the "suggest improvement" to mention that you dismissed it (choose “There was an unexpected popup in this step" category), and move on with your test. 

Example 4:
- As you test you see a pop-up that looks like an error message but doesn’t contain the word “error” in it (for example: “Uh oh. Something went wrong on our end. Don’t worry, it’s not you, it’s us. Sorry about that). Consider it as a pop-up containing an error message and report it. 

Example 5:
- One of the steps in the instruction includes a screenshot of an error pop-up that might show up and the test author asks you to close this pop-up if you see this pop-up shows up during the test -> If you see this pop-up you should follow the test author’s instructions - close the pop-up (even though it includes an error message), and move on with your test.


Example 6:
- You see a pop-up that doesn’t contain an error message, but it seems like it shouldn’t be part of the normal test flow (the instructions don’t include anything related to this unexpected pop-up) -> If you are not sure whether this is a bug or not - close it, use the "suggest improvement" to mention that you closed it (choose “There was an unexpected popup in this step" category), and move on with your test.

**New:** Click [here](https://docs.google.com/document/d/17PXKJm8isyGSnDbLLIB9mfAp5pq7lNt2WAgNz5f8qqE/edit?usp=sharing) to see answers to additional scenarios submitted by testers!