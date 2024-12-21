Features that are already implemented were tested manually. The results are presented in the following.

## TC-1: Filtering and Search for Activities - Send Search Request 
Related Use Case: [UC-1.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Use-Cases/Must-have/Filtering-and-Search-for-Activities#uc-11-send-search-request)
| Test inputs | Expectations | Actual result | Fix needed? |
| ------ | ------ | ------ | ------ |
| **Test 1.1: Main flow** <br> Specify search qualifiers on the Home Page as follows: See&Do=nature+culture, Eat&Drink=restaurant, Where=Tallinn, My needs=pet-friendly. Press search button. | Different suitable activities are displayed on the results page. | As expected. | - |
| **Test 1.2: No search results** <br> Specify search qualifiers on the Home Page as follows: My needs=pet-friendly+elderly/mobility accessible. Press search button. | The website shows the results page with the message "No activities found." | As expected. | - |

## TC-2: Filtering and Search for Activities - Search for All Available Activities 
Related Use Case: [UC-1.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Use-Cases/Must-have/Filtering-and-Search-for-Activities#uc-12-search-for-all-available-activities)
| Test inputs | Expectations | Actual result | Fix needed? |
| ------ | ------ | ------ | ------ |
| **Test 2.1: Main flow** <br> Press search button without specifying any qualifiers. | The website shows the results page with all available activities. | As expected. | - |

## TC-3: Filtering and Search for Activities - Changing Filters 
Related Use Case: [UC-1.3](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Use-Cases/Must-have/Filtering-and-Search-for-Activities#uc-13-changing-filters)
| Test inputs | Expectations | Actual result | Fix needed? |
| ------ | ------ | ------ | ------ |
| **Test 3.1: Main flow** <br> After the last test, add search filter See&Do=culture. Press search button. | The website only shows activities with “culture” tag on the results page. | As expected. | - |
| **Test 3.2: User clears all filters** <br> Clear each of the selected filters on the results page. Press search button. | The website shows all available activities on the results page. | As expected. | - |
| **Test 3.3: No activity matches new filter** <br> Add search filter My needs=pet-friendly+elderly/mobility accessible. Press search button. | The website shows the results page with the message "No activities found." | As expected. | - |

## TC-4: Viewing Activities - Activity Description
Related Use Case: [UC-2.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Use-Cases/Must-have/Viewing-Activities#uc-21-activity-description)
| Test inputs | Expectations | Actual result | Fix needed? |
| ------ | ------ | ------ | ------ |
| **Test 4.1: Main flow** <br> Submit a search request. Click on an activity listed on the results page. | The website shows a short description of the activity. | As expected. | - |
| **Test 4.2: No description available in the database** <br> Submit a search request. Find an activity without description by clicking on it. | The website shows the message "No description available." on the detailed view page of the activity. | No activity without description found. | - |

## TC-5: Viewing Activities - Opening hours 
Related Use Case: [UC-2.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Use-Cases/Must-have/Viewing-Activities#uc-22-opening-hours)
| Test inputs | Expectations | Actual result | Fix needed? |
| ------ | ------ | ------ | ------ |
| **Test 5.1: Main flow** <br> Submit an empty search request.Click on the activity “Gourmet Coffee Kadriorg: Pastries & Nature Walk“. | The website shows opening hours on the detailed activity page. | As expected. | - |
| **Test 5.2:  No opening hours available** <br> Submit an empty search request. Click on an activity without opening hours. | The system displays "not available" in the opening hours section of the detailed activity view. | No activity without opening hours found. | - |

## TC-6: Viewing Activities - Location 
Related Use Case: [UC-2.3](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Use-Cases/Must-have/Viewing-Activities#uc-23-location)
| Test inputs | Expectations | Actual result | Fix needed? |
| ------ | ------ | ------ | ------ |
| **Test 6.1: Main flow** <br> Submit a search request. Click on one of the activities. | The location is shown on the detailed view page of the activity. | As expected. | - |
| **Test 6.2: No location available** <br> Submit a search request and click on an activity without location. | The system displays "not available" in the location section of the detailed activity view. | No activity without location found. | - |

## TC-7: Account Creation - Sign Up 
Related Use Case: [UC-3.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Use-Cases/Must-have/Account-Creation#uc-31-sign-up)
| Test inputs | Expectations | Actual result | Fix needed? |
| ------ | ------ | ------ | ------ |
| **Test 7.1: Main flow** <br> On sign up page, enter first name=John, last name=Doe, email=john.doe@gmail.com and choose password “Qwert123!”. Retype password, accept terms of use and click “Sign up”. | User is signed up successfully. Redirection to home page. | As expected. | - | 
| **Test 7.2: Facebook registration** <br> On the sign up page, click on the Facebook icon. Sign up with a valid Facebook account. | User is signed up successfully. Redirection to home page. | Fails because Facebook app is not active. | YES | 
| **Test 7.3: Google registration** <br> On the sign up page, click on the Google icon. Sign up with a valid Google account. | User is signed up successfully. Redirection to home page. | As expected. | - | 
| **Test 7.4: Password does not meet requirements** <br> On sign up page, enter first name=John, last name=Doe, email=john.doe@gmail.com and choose password “Qwert”. Retype password, accept terms of use and click “Sign up”. | The user is prompted to choose a new password and is able to refill the password field. | As expected. | - |

## TC-8: User Account Managment - Log In 
Related Use Case: [UC-4.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Use-Cases/Must-have/User-Account-Management#uc-41-log-in)
| Test inputs | Expectations | Actual result | Fix needed? |
| ------ | ------ | ------ | ------ |
| **Test 8.1: Main flow** <br> Navigate to Login Page. Enter email=john.doe@gmail.com and password=Qwert123! and submit. | Test user is logged in and redirected to the Home Page. | As expected. | - |
| **Test 8.2: Test 2: Google/ Facebook login** <br> Navigate to Login Page. Login via Google/ Facebook. | The user is logged in and redirected to the Home Page. | Fails for both Google and Facebook. | YES |
| **Test 8.3: Invalid password** <br> Navigate to Login Page. Enter email=john.doe@gmail.com and password=Qwert and submit. | System notifies the user that password is invalid. | As expected. | - |
| **Test 8.4: Account not registered** <br> Navigate to Login Page. Enter email=john.doe2@gmail.com and password=Qwert and submit. | System notifies the user that email is invalid. | As expected. | - |

## TC-9: Privacy/ Security - View Privacy Policy
Related Use Case: [UC-5.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Use%20Cases/Must%20have/Privacy%20Security#uc-51-view-privacy-policy)
| Test inputs | Expectations | Actual result | Fix needed? |
| ------ | ------ | ------ | ------ |
| **Test 9.1: Main flow** <br> Click on "Privacy policy" / "terms of use" from the Sign Up Page. | Privacy policy/ terms of use is shown. | As expected. | - |





