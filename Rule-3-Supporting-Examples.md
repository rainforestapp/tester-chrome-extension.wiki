🚧 These examples will go into effect once the new tester contract is released the evening of October, 16th 🚧 


Examples for group 1: Pop-ups which indicate there is a bug 
    
-  https://www.dropbox.com/s/mlp8jlgavjeq7a2/script%20causing%20browser%20to%20run%20slowly.PNG?dl=0 
   
 - https://www.dropbox.com/s/673jj2wazh1cosv/warning%20message.png?dl=0 
   
 - https://www.dropbox.com/s/376vuwkk4ios5gl/page%20unresponsive.jpg?dl=0 
   
 - https://www.dropbox.com/s/lm5dvv7bc6d5xd7/messages%20in%20red%20font.png?dl=0 
   
 - https://www.dropbox.com/s/4v97hz3ginq9ur0/failed%20error.JPG?dl=0 
   
 - https://www.dropbox.com/s/eyh375g7od942xf/invalid%20login%20error.JPG?dl=0 
   
 - https://www.dropbox.com/s/zmg5661qlsmz3ol/server%20error.png?dl=0 
   
 - https://www.dropbox.com/s/erb0b386lnz1tjy/error%20message.JPG?dl=0 
  
  - https://www.dropbox.com/s/lceqodz1716x31d/browser%20crashed.jpg?dl=0 
  
  - https://www.dropbox.com/s/cxcd424572fwnpj/excel%20error.png?dl=0 
   
 -  https://www.dropbox.com/s/frvweu5qw0t83j3/powerpoint%20temporary%20server%20issue.jpg?dl=0

Examples for group 2: Pop-ups which don’t indicate a bug 
     
- https://www.dropbox.com/s/1eyiayc810rbkc2/chat%20message.png?dl=0
    
- https://www.dropbox.com/s/2k0d9y6tekj5ekh/loading%20popup1.png?dl=0
   
 - https://www.dropbox.com/s/y4twbktjy92u5lx/loading%20popup2.jpg?dl=0
   
 - https://www.dropbox.com/s/areqyeow3bjxce4/save-password.png?dl=0
    
- https://www.dropbox.com/s/wlvzg8h3su6c316/save-credit-card.png?dl=0

Examples for group 3: Pop-ups which may indicate a bug, but you aren't sure if this is the case
    
- https://www.dropbox.com/s/z7ocwo5tnn7fqwt/plugin.png?dl=0 
    
- https://www.dropbox.com/s/5ymwgfbq2xr33fn/confirmation%20popup-leaving%20site.png?dl=0 
    
- https://www.dropbox.com/s/bheqw9bnqi5w0d6/poup%20chat%20window.JPG?dl=0
    
- https://www.dropbox.com/s/b8naamlprhoyake/notification-computer%20name%20changed.png?dl=0 


Additional examples:

Example 1:
- If you are testing and you see a pop up asking if you want Chrome to save your password -> ignore it, and move on with your test

Example 2:
- If the first step includes instructions to close any pop-ups that you see during testing, then follow the instructions and close any pop-up that you see during testing. RF will recommend customers not to use this language since it’s very generic and prevents you from reporting error messages 

Example 3:
- You are testing and you see a pop-up asking, “Do you want to subscribe to weekly email updates?”. There are no instructions to ignore pop-ups. You should ignore the pop-up and move on with your test. If needed, close it, and move on with your test.

Example 4:
- As you test you see a pop-up with a warning message (not an error message) and there were no instructions to ignore this pop-up -> fail the test by reporting No (as it's a warning message)

Example 5:
- As you test you see a pop-up that looks like an error message but doesn’t contain the word “error” in it (for example: “Uh oh. Something went wrong on our end. Don’t worry, it’s not you, it’s us. Sorry about that). Consider it as a pop-up containing an error message and report it. 

Example 6:
- One of the steps in the instruction includes a screenshot of an error pop-up that might show up and the test author asks you to close this pop-up if you see this pop-up shows up during the test -> If you see this pop-up you should follow the test author’s instructions - close the pop-up (even though it includes an error message), and move on with your test.


Example 7:
- You see a pop-up that doesn’t contain an error or warning message, but it seems like it shouldn’t be part of the normal test flow (the instructions don’t include anything related to this unexpected pop-up) -> If you are not sure whether this is a bug or not - close it, use the "suggest improvement" to mention that you closed it (choose “There was an unexpected popup in this step" category), and move on with your test.