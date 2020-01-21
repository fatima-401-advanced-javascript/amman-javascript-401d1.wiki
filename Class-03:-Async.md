# **Javascript Runtime**

To run your code and make it understandable to the computer you need to translate it using what its called an engine.
Javasscript has many runtimes or engines ([according to this link](http://dolszewski.com/javascript/javascript-runtime-environment/) . the engine is used inside the environment).

Engines:
* Chrome V8 – this engine is used in Chrome web browser and in Node.js. It’s an open source project written in C++. 
* SpiderMonkey – this engine is maintained by Mozilla Foundation, used in Firefox.
* Nitro – this is engine developed by Apple, used in Safari.

## **V8 will be used in the following descriptions of how a Javascript runtime works:**

### **Hoisting**
The variaables and functions in Javascript, are "hoisted" to top of our code before it gets running. 

### **The Call Stack**. 
When you call the function it will pushed onto a stack in V8. So what is called on top of the stack is what is currently executed. 
The V8 has only one call stack, so only a single function can be runned at a time. 

### **The Callback Queue**
Each call stack has a callback queue that is waiting in front of browser or Node.js API. When the current function that is executed and returned it will be popped off the callback after passing results into it, and then come the next function turn that stands in the call stack queue to be executed. If an asynchronous function is invoked and pushed to V8 call stack the external engine will keep running

### **The Event Loop**
If you ask what is responsible for dequeueing callbacks the answer will be the event loop.

