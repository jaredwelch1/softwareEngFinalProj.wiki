#Testing the Site

Since the site using mainly web interfacing, unit tests are not really applicable for most of the front end functionality. [This site](https://www.quora.com/How-do-you-write-unit-tests-for-websites) mentions a tool that can create a script for testing a web page, something to explore.

#Testing the database

In order to test this, it is relatively simple. I think I can write simple C or C++ (might need to think about this, maybe I could use javascript? probably) unit tests which call the query, check the result, assert the values are correct. This shows valid data. I can write tests for a user login and password and verify the login works, since that is a back end call anyway. I can also write tests with bad queries and make sure that they fail. Not sure what other tests I can do... Maybe ask and see. 