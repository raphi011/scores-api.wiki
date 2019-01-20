# SQL
* Watch out for reserved keywords: e.g. listed [here for mysql](https://dev.mysql.com/doc/refman/8.0/en/keywords.html), as is commonly known SQL errors / warnings are less than helpful so these types of errors are hard to find.
* If writing adapters for multiple SQL providers don't try to share the DDL scripts (CREATE TABLE, ...) because there differ wildy from DB to DB.

# Testing
* Do as little mocking as possible since integration tests are the tests you can rely on the most to find bugs. Even if writing those tests and executing them takes longer than unit tests.
* This does NOT mean you should not write unit tests - sometimes **TDD** can help you find out how your interfaces should look like and get a certain amount of trust that the function does what you want it to do.   

   Often though they are a burden over time:
Unit tests that are so granular that they can be tested without mocks often don't change very often anymore resulting in 'wasted' developer time (writing the unit tests) and cpu cycles (ci-builds) because something is tested over and over even though nothing has changed. Because writing these tests in this case is only done once and unit tests are the fastest kind of tests to execute this is a minor problem.

   The bigger problem are tests that depend heavily on mocks and often have to be updated even though the signature of functions haven't changed. TODO: explain more precisely and give examples.

# Continuous Integration
TODO