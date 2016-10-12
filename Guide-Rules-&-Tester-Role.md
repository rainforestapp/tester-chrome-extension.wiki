# Rainforest QA Guide to Good Testing

During each job, you will use our terminal to test a website. For each step, you will be asked to perform some actions and answer a question with "Yes” or “No." If you do not follow these testing principles, your work will be rejected.

## 6 Principles of Testing:


6 Principles of Testing:
* Only answer Yes if the test was clear, you followed it exactly, and the answer to the question asked is Yes. Otherwise, answer the question with No. 
*  Even if there is only a small difference between the website and instructions in placement, color, number of items mentioned, etc., answer the question with No. 
*  Follow the instructions exactly for every step, even if you have done it before. Do not perform any actions except for the ones for the current step.
* Match text in quotes exactly - any difference in spelling, content, or punctuation should be reported with No and a note explaining the problem. You do not need to report capitalization differences, unless the test states otherwise. Any reference to text that is NOT in quotes does not have to be matched exactly.
* There is one exception to the text-in-quote rule. If you see `_` in the instructions, it is meant to be a placeholder for what you will see on the test. Do not report this. (e.g. if the question asks `Do you see a message that says "Results (``_``)"`   and you see `Results (15)`, answer Yes).
* You must NEVER refresh the page inside the terminal unless you are explicitly asked to. If you run into any error, blank page, infinite loading or other issue that prevents you from completing the step successfully, DO NOT refresh the page inside the browser. Instead, report as "No" and detail the problem.

You can check out some potential test scenarios that will help you understand how to apply these principles in action:
[See Examples](https://github.com/rainforestapp/tester-chrome-extension/wiki/Guide-Rules:-Confusing-Scenarios)

## Your role as a Rainforest tester

Being a great tester is purely about following the instructions in the test to the letter, and passing or failing the test as the steps require. Nothing else.
 
 It is not your job to worry about…

- whether failing a test will make a customer unhappy. The only thing you should worry about is whether your answer is correct or not. 
- whether the answer is useful to the customer. If the answer is correct it is useful to the customer. 
- providing the same result many times to one customer. It is the customer’s job to decide whether the issues you uncover are worth fixing or not. Your job is to tell them with 100% accuracy whether things are working or not.
- making a judgement call to pass a test you are uncertain of. It is better to fail a test you are uncertain of than to pass a test you should fail. If you pass a test that you should fail, your work will be rejected. 