**# Bearer Authorization**
Rather than continually sending username+password over the internet, or undergoing the long OAuth process, we are able to use a secondary authentication method called “Bearer Token”

* Bearer Tokens are sent to the user/client after the initial signin process has completed.
  * Clients must make every subsequent request to the server with that token, in the header
* Authorization: Bearer encoded.jsonwebtoken.here
* The server opens the token, does the re-authentication, and then grants or denies access
* In express servers, this can be done in middleware, in conjunction with a user model

