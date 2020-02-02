**# User Modeling**
User models that have sensitive data that should NEVER be sent to client applications. If your application requires that users be able to read each others personal information, create a second Profile model to hold that data and strictly limit access to the Profile model. Safely using a second model will ensure that no users will accidentally (or maliciously) get access to sensitive information.

**# Cryptography**

It is the science which studies methods for encoding messages so that they can be read only by a person who knows the secret information required for decoding, called the key.

**# Hash Algorithms**
This takes a piece of data and produces a hash that is deliberately difficult to reverse.

**# Basic Authorization**
Basic Authorization is a common method used to send a username and password in an HTTP request. The username and password are joined with a ‘:’ then “base64 encoded” and placed after the string ‘Basic ‘. The resulting string is set to the value of an Authorization header.