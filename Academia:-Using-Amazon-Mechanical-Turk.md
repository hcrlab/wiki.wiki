### Preparing the HIT
* Design your task to be easily completed within an hour. You'll face challenges designing long HITs, including sustaining attention and pricing fairly. Also, the longer the HIT, the more any technical glitch gets amplified.
* Prepare clear instructions, ideally with images or interactive tutorials.
* State criteria for rejection in the instructions.
* Always have a mechanism for identifying bad workers.
  * For annotation tasks: if you have gold data, be sure to mix some of it in so you can identify bad annotators.
  * For qualitative tasks:  If your task is all survey, include redundant items and make sure they match (or any other kind of attention check). It's harder for spam to go unnoticed with free response questions.
* UW mandates a fool-proof embezzlement and tax paperwork prevention method; a question on every HIT that asks "Are you an employee of the University of Washington, family member of a UW employee, or UW student involved in this particular research?". Don't allow people to do the HIT if they say yes.
* Leave an open ended question at the end for comments on the HIT. In the piloting stage, you might consider encouraging bug-finding by advertising a bonus for reports.

### Issuing the HIT
* Rule of thumb: price for minimum wage ($15/hr)
  * Expect to respond to the marketplace; sometimes workers are much faster than you initially expect, so you can safely drop the compensation. If the total compensation is higher than a few dollars (common in our HITs), you become a larger target for hit-and-run spammers, so lowering compensation can put you more in line with the market and reduce this effect.
* Many workers only look at high-volume HITs; they want something they can get good at and reliably make money from. One-off HITs are a risk. Because of this, expect slower uptake for low-volume HITs.
* If you're not certain about some parameter (e.g. pricing, amount of work to put in a single HIT), just run a pilot batch. It's cheap.
* The "Assignments per HIT" feature lets you show the same HIT to multiple workers. This is handy, but also has a surprise price hike when you want to do more than 3 assignments per HIT, and will cause the platform fee to double to 20%. This really only matters when you're scaling up, but to avoid by adding some language to the HIT saying "Please only fill out once, repeat submissions will be rejected" and issuing as many individual HITs as you need.
* A simple approval rate qualification helps tamp down spam: "HIT Approval Rate (%) for all Requesters' HITs greater than 95"
* If you're gathering written responses and you expect to analyze these (common in our tasks), you can approximate an English fluency qualification by restricting location to "one of AU, CA, NZ, GB, US"

### Monitoring
* For most tasks <1 hour long, expect to see the first results come back quickly. If you don't see submissions within 2 hours, something is wrong (there's a bug preventing submission, or the HIT is priced _really_ badly).
* Keep a close eye on the email inbox for the requester account. Workers may report bugs or other issues.
* Use TurkerView and TurkerHub to see what workers think of the HIT

### Paying
* Review and approve submissions as quickly as possible. The same day that the batch completes is preferable. Workers can see how long your account takes to pay on average, and naturally prefer requesters that pay promptly.
* Don't reject a HIT based on work time alone. There are outlier workers that are both quick and effective.
* Give precise explanations for rejections. Example: "Responded to open ended question #3 with 'OKAY', which did not answer the question". Reference the criteria you ideally outlined in your instructions.
* Compensate people who report bugs, and give the benefit of the doubt. If they weren't able to submit the HIT, you may have to create a special compensation HIT for them to complete. This can be a blank page with a sentence saying sorry and thanks for emailing with 0.00 compensation, then bonus the worker the right amount manually.