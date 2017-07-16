### Browser-based

Here are the guidelines for our first iteration of a browser-based automated testing suite

1. The first priority of the testing suite is to be useful as a post-deployment production validation test. 

2. The second priority is for the suite to be portable to other environments, likely by means of some modifiable input data set that corresponds with database-stored account data.

3. Assume that there is one stable test account specifically designed for the suite's execution. So, for instance, tests that invoke a login will use a specific set of credentials to access the test account.

4. The suite should be invokable from any browser that has access to the app. by some means of authenticating the human tester.

5. The suite should output some type of browser-friendly reporting about which tests passed and failed. (OK to require a browser plugin in order to invoke and access reports.)

6. Examples of the types of tests we would like to automate: User good login; User failed login; Create a new meeting; Delete a meeting; Add a new user; New user enrollment.

7. HTML doc markup (such as ids for important form elements) are all malleable. We can create what we need in this regard.

8. A common technology for this sort of testing is [Selenium](http://www.seleniumhq.org/). Let us explore other possibilities. 


### Code-based

TBD