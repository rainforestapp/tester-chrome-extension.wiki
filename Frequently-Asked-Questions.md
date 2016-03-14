**Why have I been blocked? How long am I blocked for?**

We block testers for failing to follow instructions during jobs or violating our policies in this Wiki or the guide (seen during tests). Blocks are permanent for everyone and mean you cannot do tasks with Rainforest in the future on the blocked account or any other account you create. You can read our [Blocking Policy](https://github.com/rainforestapp/tester-chrome-extension/wiki/Blocking-Policy) for more information.

**How do I start testing for Rainforest?**

You must register with a CrowdFlower channel or Amazon Turk and find our task “Test A Web Application.” Once you add your email address during a job, you can register for a Portal account and install our Chrome extension to get notified of new work. (This is currently difficult due to https://github.com/rainforestapp/tester-chrome-extension/issues/24)

**I don’t see jobs on CrowdFlower.**

This is due to all the work being taken by testers using the Chrome extension. If you already have an account that has been paid by us in the last several months, you can sign into your Portal account and install the extension to get jobs. Otherwise, you must get a job on CrowdFlower directly (currently difficult due to https://github.com/rainforestapp/tester-chrome-extension/issues/24).

**I haven’t received a job in X months.**

This is likely because you haven’t completed a CrowdFlower job recently enough for us to be able to pay you. You must get a new Rainforest job on CrowdFlower to refresh your payment info, and then you can begin using the Chrome extension.

**I can’t sign into the correct portal profile.**

Each account on CrowdFlower is tied to one Rainforest Portal account. You may have the same email address tied to multiple accounts (this behavior has been fixed), so you’ll have to log in to one of the accounts and change the email address associated with it. If you’re not sure what your email address is on the account, you can see it while doing a job on the respective CrowdFlower account.

**Can I change my CrowdFlower ID used for payment?**

Each CrowdFlower account has a different Rainforest Portal account associated with it. If you have done tests and gotten paid using your new ID, you can use it by logging into its portal account and reinstalling the Chrome extension. Otherwise, it is currently very difficult to start working on a new account due to this issue: https://github.com/rainforestapp/tester-chrome-extension/issues/24. You can check that page to see when there is an update and fix for this. 

**When will you create an extension for Firefox?**

At this time we don't have plans for a Firefox version of the extension, as we already have a high volume of Chrome extension users who want more work from us.

**I am getting a lot of "Ooops: another worker accepted the job....", what's wrong ?**

This is by design and expected.  The extension polls for work available to assign to you.  Once it finds a job, it will pass along the assignment link to your browser in a new tab and open it, and only then, work is reserved to you. At any time during the process of checking, assigning, passing URL and opening, another person may have gotten the job before you, as everyone is competing for work from a common pool.  If there is another job available to assign, you will receive it, otherwise you will get the "oops" which simply means that there is no work AVAILABLE to assign to you at the moment. 

**Why are the 'bonus paid' values shown in my history, higher than the ones I receive to my channel ?**

The payment you are receiving is correct.  Since this is an externally managed task, it does not automatically deduct the commission to the channel you are working from.  Once the payment is sent to your channel, it will only then automatically deduct the commission. So for instance, if you have earned $1.00 (100c) from a job and the channel you get paid to, takes 30%, you will receive $0.70.   Regular CrowdFlower tasks interface directly with the API and therefore show the true value from the start as it automatically takes into account the channel commission.
