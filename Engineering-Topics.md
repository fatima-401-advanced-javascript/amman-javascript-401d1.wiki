**Coding is about thinking!**

If think learning the tools helps you to be a good programmer, I'm sorry to tell you that you are wrong!
Having the tools withouth the programming logical thinking is like having a hammer without having any clue how to hit a nail to the wood!

And having the patience as well is the key, try to embrace the saying  “measure twice and cut once,”  so you need to take your time to understand the problem before you start solving it.

Some steps would be awesome to go through to solve a problem that faces you:
read it --> solve it manually (using sample data) --> try to make it as simple and short manually as much as you can --> writ it with pseudo-code --> use real code --> simplify and refactor you code

As Albert Einstein said once: if you can't explain it to a six year old, you don't understand it yourself. so try to pretend that you need to explain it to someone.

Don’t forget to write down the comments how did you figure out the solution which will help you at the long run.

If you are starting to be stressed and overwhelmed with many tasks that you need to finish in no time, it means you already wasted your time before!

to overcome the procrastination simplicity is the key break your tasks into sub-problems. 

Understand – plan – divide – stuck?

The five whys are used for drilling down into a problem and the five hows are used to develop the details of a solution to a problem.

=======================================

These are some extra notes for the Bookmark section that I went through in a hurry

Nodejs

When Node.js is installed on a system, it provides a program called node, which is used to run JavaScript files.

 

You can use node shell in 2 ways

The first one is to run a js file (node someFile.js) and the second one is by typing the commands at the CLI after typing the word (node)

To exit the node shell you can type: process.exit(0)

 

Inside (using vim) a file we create called showargv.js we write a single command which is ( conole.lg(process.argv)

And then type this at the node shell:

Node showargv one –and two

So The process.argv property returns an array containing the command line arguments passed when the Node.js process was launched


What is binding?  ( external info that I liked)

Rather than understanding what node.js bindings are, it is more useful to understand what "bindings" are in the first place.

Let's say you are writing a web application where a node.js (JavaScript) backend:

receives requests from clients,
conducts queries to databases,
sorts the query results and finally
returns the results to the client.
Now normally you would write all the code yourself. However, you know that there is an excellent sorting library that can take care of step 3 (i.e. sorting query results). The only problem is that the library is written in a system programming language such as C/C++ whereas your code is written in JavaScript. Normally you can't use that library in your code because they are in different programming languages, but with bindings, you can.

 

So Bindings basically are libraries that "bind" two different programming languages so that code written in one language can be used in code written in another library. With the presence of bindings, you don't have to write all the code again just because they are in different languages. Another motivation for bindings is that you can benefit from the advantages of different programming languages. For example, C/C++ are much faster than JavaScript. It might be beneficial to write some code in C/C++ for performance purposes.

Consider modules to be the same as JavaScript libraries.

A set of functions you want to include in your application.

To include a module, use the require() function with the name of the module:

At the core of node we have this concept called module

Every file in node application is considered a module

modules are not available globally, but rather they are local scoped, so you need to export it and make it public when you need to use any of them. (unlike console and process.argv which are globally scoped)

When a string that does not look like a relative or absolute path is given to require, it is assumed to refer to either a built-in module or a module installed in a node_modules directory.

A common way to install such libraries is by using NPM, which we’ll come back to in a moment.

$ node main.js JavaScript ( is like passing the argument to the console inside the main.js file)

Node.js runtime is basically what will understand your javascript code and execute it to produce a result.

Npm package manager is a tool which will allow you to install third party libraries (other people's code) by using the command line.

The relations between modules are called dependencies. When a module needs a piece from another module, it is said to depend on that module.

When a problem is found in a package or a new feature is added, the package is updated. Now the programs that depend on it (which may also be packages) can upgrade to the new version.