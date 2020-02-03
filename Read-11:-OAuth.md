**# OAUTH2.0**
If you’ve ever seen and/or used the pop-up dialog box to “Login With Google” (or Facebook, or Github), you’ve used OAuth as a client (user). What’s really going on? Officially, OAuth is “an open standard for access delegation.

**# How does OAuth work?**

Through a series of “handshakes”, an application such as an Express Web Server asks the user if it’s ok to login as them at some remote service, and then begins the process of authentication and access.

* Application spawns the “Login Using xxx” window, asking for specific permissions
* User Agrees to allow this to happen
* Remote service (i.e. Google) contacts the application with a one-time-use Code
* The application calls back to a special address on the remote service to exchange that Code for a Token
* Once the token has been granted, the application will then be able to contact the remote service, using that Token to access information on behalf of the user
