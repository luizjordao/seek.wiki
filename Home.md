# **Seek Web Api**

This solution is divided in 3 (three) parts:

* Application
* Migrations
* Tests

The first part (Application), contains a Web project and a Class Library. The web project contains the API wich calls many modules on the Class Library, responsible for the business logic, entities, infrastructure, etc.

The Migrations project is used in order to keep track the database and also go up and down on its versions.

The Tests project contains a simple unit test for this application, which is not fully covered yet.
