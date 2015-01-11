
Run through smoke test


### Prerequisites

* Access to remote test server
* or: local
  * LAMP stack
  * Mail server
  * Wordpress
* Administrator user account
* Three email accounts


### Testing area

http://kuanyin.ihavearrived.org/


### Definitions

* Caller: Wordpress "subscriber" user
* Empathizer: Wordpress "contributor" user


### Procedure


1. Register a caller on empathy app site by pressing "register" in the sidebar "meta" area
1.1 enter a valid skype name
1.2 enter an email address that you have access to

2. Create a skype account with name "empathizer_{your-first-name}"

3.0  Log out before proceeding
3. Register an empathizer (called "contributor" in wp) on empathy app site by going to the admin area and then choosing "Users" -> "Add new"
3.1 use the same name as in step 2 above: empathizer_{your-first-name}
3.2 use another email address than in step 1 above

4.0 make sure you are logged in as an empathizer
4. Go to front page of empathy app website and see the skype button/icon showing status

5. Verify that when hovering over the icon there is a link shown (in firefox in the bottom left corner) with a skype uri (for example (skype:tord_dellsen?call)

6. Go to the "Email form" page of the empathy app website
6.1 fill in the caller name
6.2 fill in a number (number of minutes)
6.3 click send

7. Go to your email account that was used when registering the caller
7.1 within one minute an email should appear there (if not check the spam folder)
7.2 open the email and verify that the info is correct (number of minutes, 

8. Click on the link in the email
8.1 verify that the number of minutes is used on the newly loaded page

9. drag the slider (there's a bug here: https://github.com/EmpathyApp/EmpathyApp/issues/17)

10. click the donate button to open the stripe dialog

11. fill in the test credit card details:
test card number: 4242 4242 4242 4242
the other numbers can be anything
11.1 press the pay button

12. verify that the text says you have paid the expected amount



### Expected result
