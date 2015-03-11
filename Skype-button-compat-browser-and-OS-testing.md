* This test only covers testing of pressing the NSS button to call, **there are other skype compat tests that we need to take into account when deciding which systems are supported**
* Please note: All tests **assume that skype has been started**
* The table assumes the latest vesrion if not otherwise specified
* The two letters within the square brackeds show which person conducted the test

Browser \ OS ->   | Ubuntu 14 | Win7    | Win8    | Android | MacOS X | iOS ver??
------------------|-----------|---------|---------|---------|---------|-----------
Firefox           | OK [TD]   | OK [TD] | ***NOK*** (2) |         | OK [SJ] |
Chrome            | ***NOK*** (1)   | OK [TD] | OK [SK] | OK (3)  | OK [PK] |
IE                | N/A       |v8:OK [TD] v11:(5)| ? [Ph] | N/A     | N/A     |
Safari            | N/A       | OK [TD] |         | N/A     | OK [SJ] [PK] | OK [PK]
Notes             |           |         |         | (4)     |         |

1. [TD] Does not work, only starts a search
2. [PB] We need to click a 2nd time for the call to start, [BG] NOK, huge problems
3. [TD] Off-topic: We had problems with the AJAX updates
4. Andriod browser is OK, UC browser is OK
5. [TD at TSDs computer] both calls and does a search
