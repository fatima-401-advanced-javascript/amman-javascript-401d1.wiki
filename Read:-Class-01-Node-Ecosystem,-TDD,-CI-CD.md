# **Get rid of your bad habits in using the computer:**

* Come up with your own system of naming the files
   1. Use lower case for naming
   2. Use kabob-case (“-“ separated words) 
   3. If you want to prioritize your file, make it all uppercase 
* Keep your files at one place
* Practice git commands on your projects

# **Node.js**

it is an open source framework for writing Javascript on your operating system.

compromised of the V8 Javascript runtime (that supports ES6 and written in C,C++, and js) and the NodeAPIs. 

**# package.json**

The package.json file is used to describe and configure a Node.js package. So it is a data has the information about your own project.

it includes: the name/ version/licence/version/scripts/dependencies on modules that your package need to run.

The only two fields that are required by a package.json are name and version.

We often use npm init or npm init -y to automate the creation of the package.json file.

**The dependencies **property is used to define the dependencies that a module needs to run in production. 
Dependencies that your project needs to run, like a library that provides functions that you call from your code.
They are installed transitively.

**The devDependencies** property is usually used to define the dependencies the module needs to run in development.
Dependencies you only need during development or releasing, like compilers that take your code and compile it into javascript, test frameworks or documentation generators.
They are not installed transitively.

* If a package **has external dependencies**, they are listed by name and version under the fields dependencies and devDependencies. 
* If the package **depends on an external package to run**, the external package should be listed under dependencies. 
* If the **external package is only needed in development (like a testing framework)**, it should be listed under devDependencies. 

_package.json_ files can have a scripts field where keys can be associated with unix commands. This gives us the ability to create custom automation scripts.
To describe and configure a Node.js package we use package.json

# **Semantic Versioning**
Let us say you want to upload an enhanced versionof your own and you already put a version 0.0.0 how you decide to update it? 
will if you want to do an incompatible API changes, you put it this way 1.0.0 (major change)
When you add functionality in a backwards-compatible manner, you name it this way 0.1.0 (minor change)
When you make backwards-compatible bug fixes, you name it 0.0.1 (patch version changing)


# **CommonJS modules**
These modules enables developers with the ability to organize their code into small files that define specific functionality. 
This plays a huge role in allowing Javascript developers to build large and scalable applications. In a CommonJS module, anything that is assigned to module.exports can be accessible to another module through invoking the require function. The require function expects a relative or absolute path to the module being imported, like require('./relative/path/to/the/module.js'). CommonJS modules can not be co-dependent, meaning that if module “A” requires module “B” then “B” can not also require “A”.

# **Test Driven Development**
is a methodology for writing code. It relies on a very short development cycle, which means that it expects developers to create small and testable features. 
TDD can speed up development time, validate the integrity of new code, and help developers understand their goals.
**TDD is broken down into three steps - red, green, and refactor:**
**RED**
Make a plan for the code that needs to be written. Write tests that will run your code and check for expected behaviors. At this point, if you run your tests, they should fail (red).

**GREEN**
Write code to pass the specifications of your tests, without making it perfect. If you succeed, when you run your tests, they should pass (green).

**REFACTOR**
Refactor your code for speed, memory optimization, and most importantly readability. Your tests should still pass after this step.



