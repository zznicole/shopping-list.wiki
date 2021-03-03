API
===
All entry points for the API are in server.js, and consists of both GET and POST requests.

User registration and verification
==================================

*Api:* /signup

When the user is first registered, three objects are created of classes UserId, User and UserPassword. They are kept together with a verification code and creation time in a lookup table in memory and not saved to the database. At this point the user cannot login yet.

An email is sent to the user with a link containing the user id and verification code.

*Api:* /verifyuser

Once the user clicks the link, the previously stored objects (User, UserId and UserPassword) are looked up and the verification codes compared between whats in the incoming request and the code stored with the user objects. If matching codes, the User, UserId and UserPassword objects are stored in the database and the user can now log in to the application.


Authentication
==============

Email sending
=============
Emails are sent through AWS SES.


Classifier/Aggregator
=====================