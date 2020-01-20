# **Functional Programming**

# **Paradiagrams/ Models:**
* Functional programming => to module your solution as pure functions
* Procedural => to module your solution as sequential steps.
* Object oriented => when modeling your solution in objects that has communication between.

Having the same result when running your code when passing the same value means that your code is pure, but if you end up with different results it means this code is impure, as making an API call.

## **What does "Higher order functions" mean?**
It is the function that takes in another function as an input or as an output. which is pure, has immutable state, as map, filter, reduce.

# **Objects and Inheritance**
It uses prototype-based inheritance. 

It basically says that the prototype _objects_ when its properties and methods are attached  to it. They become usable for the object itself and its descendants.

## **Prototypal Inheritance example: **
`function Animal(name) {`
  `this.name = name;`
`}`
`Animal.prototype.walk = function() {}`

`function Turtle(name) {`
  `// I can do all the things animals can do!`
  `Animal.call(this, name);`
`}`
`// Unlike other animals, turtles can live longer`
`Bird.prototype.liveLong = function() {}`

Let us see how does the above example looks like when using the classes, knowingly that function() becomes=> class {} and a call() becomes=> extends:

`class Animal {`
  `constructor(name) {`
    `this.name  = name;`
  `}`

  `walk() {}`
`}`

`// Thanks to 'extends', all turles can now do all things animals can`
`class turtles extends Animal {`
  `// Turtles can also do their own thing.`
  `liveLong() {}`
`}`

**## Errors**

Built in error messages in javascript are an important tools for debugging a broken code. Besides, you can make your own error message. Which occurs during the production. 

**## What features should a good error message have?**

* a timestamp so that a timeline of the error can be made
* a message about the problem that occurred
* a message about the cause of the problem
* a consistent format (so that it can be parsed and searched)
* a severity level (low, med high) or (0 - 10)

**## Handling errors**
Javascript functions can throw errors.it has a try {} catch (error) {} syntax for handling this.

