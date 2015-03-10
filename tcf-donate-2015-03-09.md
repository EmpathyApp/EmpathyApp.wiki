Reviewed by:
* Tord


## Preparation

* One caller account
* One admin account
* **Stripe empathy app access** (dashboard etc)
* PLEASE NOTE: assumes you are using private and public ("shared") test keys (can be seen in the empathy app settings area) *Do not enter your own credit card number in this test*, a test number will be given in the testing procedure that you can use
* *Three unused donation links* (can be easily generated following part of the tfc-send-email test case)


## Procedure

#### 1. Find an unused donation link (for example in an email)

#### 2. Log in as an admin and find the record corresponding to that specific link (maybe at the top of the list if the record has recently been created)
Expected result: You see that all columns have been updated for this specific record *with the exception of the value for the actual donation which is -1*

Result: OK

> 51	2015-03-09 22:33:20	21	-1	21	id-54fe1fb0daa6e5.08529047	empathizer_tord	empathizer_tord
> 50	2015-03-09 22:33:04	11	-1	11	id-54fe1fa08f1712.56082570	tord_dellsen	empathizer_tord
> 49	2015-03-09 22:32:27	31	-1	31	id-54fe1f7b461d73.55072579	h_seldon	empathizer_tord

#### 3. For donation link **1 (one)**: Load (or click on) the link
Expected result: You see
* that the donation-form page is loaded
* the donation slider
* the amount and it matches the amount given in the url parameter

Result: OK

#### 4. Drag the donation slider to the bottom, to the top and then back some distance
#### 5. Press the "donate" button
(Please be aware: It will take a while before the next screen is loaded (maybe 20 seconds) becase the stripe servers are contacted to see if the user is known from before)

#### 6. Fill in
* Card nr: 4242 4242 4242 4242
* Date and verification nr can be anything
#### 7. Leave the "remember me" checkbox unchecked
#### 8. Press "pay x" and note the time
Expected result: You get to the "donation-sent" webpage

Recorded: 00:37

Result: OK ("Success! Charged 3 dollars")

#### 9. Go to [the Empathy App stripe payments page](https://dashboard.stripe.com/test/payments/overview) to check that the *virtual* money has been transfered
Please make sure that you are in TEST mode (not LIVE) (there is a switch in the upper left corner)

Expected result: You can see that the amount has been transfered at the time noted previously

Result: OK (It took three minutes before showing up on the dashboard, but was shown earlier in "payments")

#### 10. Go to Call Records in the admin interface and find the new record
Expected result: You can see that the value in the column "actual donation" has been updated

Result: OK

> 50	2015-03-09 22:33:04	11	3	11	id-54fe1fa08f1712.56082570	tord_dellsen	empathizer_tord

#### 11. For donation link **2 (two)**: Repeat the process in 3-10 above but activate the "remember me" checkbox and fill in any additional details required
Expected result: You can see that the amount has been transfered at the time noted

Result: OK (time not checked)

#### 12. For donation link **3 (three)**: Repeat the process in 3-10 above
Expected result: You can see that the amount has been transfered at the time noted previously. This time you will not have had to fill in any details at all or get an sms with a confirmation number

Result: OK (time not checked)

#### 13. For donation link **1 (one)**: Repeat the process in 3-10 above
Expected result: You get a message similar to this one: "You have already made a donation for this call!"

Result: OK ("You have already made a donation for this call!")

#### 14. Load the url without any arguments at the end (for example http://coetzee.ihavearrived.org/)
Expected result: You get a message similar to this one: "Error: No token given. Please go back to the email and click on the link again"

Result: OK ("Error: No token given. Please go back to the email and click on the link again")

#### 15. For donation link **2 (two)**: Change one of the symbols in the dbToken value and repeat the process in 3-10 above
Expected result: You get a message similar to this one: "Error: Incorrect token! (Token does not exist in the database)"

Result: OK ("Error: Incorrect token! (Token does not exist in the database)")
