# SQL
* Watch out for reserved keywords: e.g. listed [here for mysql](https://dev.mysql.com/doc/refman/8.0/en/keywords.html), as is commonly known SQL errors / warnings are less than helpful so these types of errors are hard to find.
* If writing adapters for multiple SQL providers don't try to share the DDL scripts (CREATE TABLE, ...) because there differ wildy from DB to DB.