For a graphical overview, please scroll to the bottom of this text


### Prerequisites

* Access to remote test or dev server
* or: local
  * LAMP stack
  * Mail server
  * Wordpress
* Administrator user account
* Three email accounts


### Testing area

http://kuanyin.ihavearrived.org/

(or if you have a remote dev account this works as well)


### Definitions

* Caller: Wordpress "subscriber" user
* Empathizer: Wordpress "contributor" user


### Procedure

1. Register a caller on empathy app site by pressing "register" in the sidebar "meta" area
  1. enter a valid skype name
  2. enter an email address that you have access to

2. Create a skype account with name "empathizer_{your-first-name}"

  Log out before proceeding

3. Register an empathizer (called "contributor" in wp) on empathy app site by going to the admin area and then choosing "Users" -> "Add new"
  1. use the same name as in step 2 above: empathizer_{your-first-name}
  2. use another email address than in step 1 above

  Before proceeding: Make sure you are logged in as an empathizer

4. Go to front page of empathy app website and see the skype button/icon showing status

5. Verify that when hovering over the icon there is a link shown (in firefox in the bottom left corner) with a skype uri (for example "skype:tord_dellsen?call" or "skype:echo123?call")

6. Go to the "Email form" page of the empathy app website
  1. fill in the caller name
  2. fill in a number (number of minutes)
  3. click send

7. Go to your email account that was used when registering the caller
  1. within one minute an email should appear there (if not check the spam folder)
  2. open the email and verify that the info is correct (number of minutes, 

8. Click on the link in the email
  1. verify that the number of minutes is used on the newly loaded page

9. drag the slider (there's a bug here: https://github.com/EmpathyApp/EmpathyApp/issues/17)

10. click the donate button to open the stripe dialog

11. fill in the test credit card details:
  1. one of your email addresses
  2. test card number: 4242 4242 4242 4242
  3. the other numbers can be almost anything
  4. press the pay button

12. verify that the text says you have paid the expected amount


### Graphical overview

![Before call](https://cloud.githubusercontent.com/assets/10245688/5697024/e43f9c26-99e4-11e4-9060-9edaf79a66dd.jpg)

![After call](https://cloud.githubusercontent.com/assets/10245688/5697023/e3815e96-99e4-11e4-94db-98df20afe3a4.jpg)
