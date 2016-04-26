## Test Case ID: TC1

**Test Priority:** High

**Module Name:** Registration

**Test Title:** Registering with Email, Username and Password

**Description:** A user shall be able to register the system via using his email and password

**Test Designed By:** N.Şeyma Ertem

**Test Design Date:** 20.04.2016 

**Test Executed By:**  

**Test Execution Date:** 

**Pre-condition:** N/A 

**Dependencies:** A valid email address, a unique username, a valid password

Steps | Test Steps | Test Data | Expected Result | Actual Result | Pass/Fail | Notes
------------ | ------------- | ------------- | ------------- | ------------- | ------------- | -------------
1 | Enter a Username | seymaertem | | | |
2 | Enter an e-mail address | seyma.ertem@gmail.com | 'e-mail' isn't used before. | | |
3 | Enter a password | Seyma123456 | | | |
4 | Reenter the password | Seyma123456 | | | |
5 | Click “Sign Up” button | | If the username is unique, the password is entered and two entered password match, the email is valid and not used for another account, then the homepage is loaded. | | |

## Test Case ID: TC2

**Test Priority:** High

**Module Name:** Login

**Test Title:** Login with Email or Username and Password

**Description:** A user shall be able to login to the system via using his/her email or username with a related password.

**Test Designed By:** N.Şeyma Ertem

**Test Design Date:** 20.04.2016 

**Test Executed By:**  

**Test Execution Date:** 

**Pre-condition:** N/A 

**Dependencies:** A registered email address or a unique username with a matching password

## Test Case ID: TC3

**Test Priority:** Moderate

**Module Name:** Follow a Teacher

**Test Title:** Following a Teacher account

**Description:** A user, weather a student or a teacher, shall be able to follow another teacher account.

**Test Designed By:** N.Şeyma Ertem

**Test Design Date:** 20.04.2016 

**Test Executed By:**  

**Test Execution Date:** 

**Pre-condition:** User must be logged in, the user shouldn’t be following the teacher account already.

**Dependencies:** N/A

## Test Case ID: TC4

**Test Priority:** High

**Module Name:** Search

**Test Title:** Searching a topic. 

**Description:** A user, weather a student or a teacher, shall be able to search topics. 

**Test Designed By:** N.Şeyma Ertem

**Test Design Date:** 20.04.2016 

**Test Executed By:**  

**Test Execution Date:** 

**Pre-condition:** User must be logged in.

**Dependencies:** N/A