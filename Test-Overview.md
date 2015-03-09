Document reviewed by:
* Tord


### Way of working for testers

[Link to docs](https://github.com/EmpathyApp/EmpathyApp/blob/master/docs/ways-of-working/tester.md)


### Test record

Test case | TC+EA ver | Test protocol | Result | Browser/OS | Tester
--------- | --------- | ------------- | ------ | ---------- | ------
- | - | [[tcf donate 2015 03 09]] |  | FF36/Lub14 | Tord
- | - | [[tcf nss 2015 03 09]] | ***NOK*** | FF36/Lub14 | Tord
- | - | [[tcf send email 2015 03 09]] | OK | FF36/Lub14 | Tord
- | - |  [[tcf login 2015 03 09]] | OK |  FF36/Lub14 | Tord
- | - | [[tcf registration 2015 03 09]] | OK | FF36/Lub14 | Tord
- | - | [[tco browser compat 2015 03 07]] | ***NOK*** | Tord + Peijman
[tcl-load](https://github.com/EmpathyApp/EmpathyApp/blob/master/manual-testing/tcl-load.md) | [611707e3af](https://github.com/EmpathyApp/EmpathyApp/commit/611707e3af235ff056a2ae14cb8e5f5b54a6b25e) | [[tcl-load-2015-03-02]] | <-- | - | Tord
[tcl-performance](https://github.com/EmpathyApp/EmpathyApp/blob/master/manual-testing/tcl-performance.md) | [f1eb32d2e8](https://github.com/EmpathyApp/EmpathyApp/commit/f1eb32d2e8a44a278ff8ffe8bc0dda5060188d57) | [[tcl-performance-2015-03-02]] | <- , Yslow: 65/67 | FF35 / Ubuntu14 | Tord
tco-backup-and-restore | 2c0c6b93d4 | [[tco-backup-and-restore-2015-03-03]] | OK | N/A | Tord
*Please fill in with more tests!* <3 |

Notes on how this table can be used:
* The version of the TC and EA is the same since each git commit specifies a global version. *Therefore it is important that the test case and the Empathy App version that you use are matching.*
  * This is not a problem if you always use the latest version of the app before running and always look at the latest version of the test cases
  * Another way to ensure that you are using the same version is to look in the source of the version of the app that you actually are running. This is possible since we include all test cases in the manual-testing/ directory
* If you need to give details about the test run you can use results column and link to another wiki page
  * Ex 1: you can link to a detailed test protocol
  * Ex 2: you can link to detailed test results for a failed test


### Test areas and testers

Please note that *any person is welcome to update the documentation and to run tests,* this is only to give an overview

Area          | TC doc writer | Testers
------------- | ------------- | -------
Functionality | Tord          | Peijman
Load          | Tord          | Tord
Security      | Top secret    | Top secret
Usability     | Peijman       | Peijman

Tester   | OS        | Browser
-------- | --------- | -------
Tord     | Ubuntu 14 | FF 35
Tord     | Android 4 | ____
Peijman  | 
Niharika | 


### Test areas

At the beginning of each filename there are three letters where "tc" stands for test case and...
f stands for functionality (test case)
l: load
s: security
u: usability
o: other

#### Functionality

These tests are best run in this order:

1. [tcf-registration](https://github.com/EmpathyApp/EmpathyApp/blob/master/manual-testing/tcf-registration.md)
2. [tcf-login](https://github.com/EmpathyApp/EmpathyApp/blob/master/manual-testing/tcf-login.md)
3. [tcf-nss](https://github.com/EmpathyApp/EmpathyApp/blob/master/manual-testing/tcf-nss.md)
4. [tcf-send-email](https://github.com/EmpathyApp/EmpathyApp/blob/master/manual-testing/tcf-send-email.md)
5. [tcf-donate](https://github.com/EmpathyApp/EmpathyApp/blob/master/manual-testing/tcf-donate.md)


#### Load


#### Security

Top secret, if you have access please see [our google drive area about security](https://drive.google.com/folderview?id=0B_YFLvEhbTAqfnpzYllveG9iMmJHNHJuVjVqQ0JfVDNsRGlTX1duVjZtVWdTZ1YyRUlIaUE&usp=sharing)


#### Usability
