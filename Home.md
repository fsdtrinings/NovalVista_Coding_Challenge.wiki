## _**Welcome to the NovalVista_Coding_Challenge **_

_**This is the coding challenge , in which student have to identify and resolve the bug and throw two custom exceptions**_

Under this application student will get two entities , User & Resource

* User entity is an object related to login user , whereas
* Resource entity is an information of file
consists 
 String FileName
 string information ; // any random information 
 and 
 int completion; // some completion status of the file
 
_**code link**_
[https://github.com/fsdtrinings/NovalVista_Coding_Challenge](https://github.com/fsdtrinings/NovalVista_Coding_Challenge)
 --------------------------------------------------------------
 
 Application has 4 users , stored in an ArrayList in file MyDatabaseConfiguration.java
 
 application has many bugs , which are as follows
  1. Application allows all users to login even after entering wrong password.
  2. Application does not allow users to view resource , even when they have been assigned with this role
  3. During entering user credentials , When user roles are null (case of user 3 "lee") , even then User will get the message 
         _"Invalid User details or user not exist"_
   replace this error message with relevant Exceptions
   such as
    3.a) InvalidUserCerdentialsException
    3.b) RoleNotAssignedException
