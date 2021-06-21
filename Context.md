### What is Context?
Context is related to objects. It refers to the object to which a function belongs. When you use the JavaScript “this” keyword, it refers to the object to which function belongs or piece of code which is being executed at the moment.

There are 2 fases
* Creation Phase
* Execution Phase

### The creating phase
The JavaScript compiler will run the code multiple times, right before it goes on to the executing phase. In the creation phase the compiler will take all the declarations, and store them in the memory without their specific value. They have an assigned value of undefined. After the first run is done, and the compiler has all the declarations hoisted. The ``` this ``` keyword is created, and stored in the memory. 


### The Execution phase
In this phase assignments to all those variables are done and the code is finally executed.

```javascript
let person = {
  firstName: "Mark",
  lastName : "Wittenbergen",
  id       : 1234,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```

and this will be the outcome of the function
``` 
Mark Wittenbergen
```

## This
`This` Refers to a Global Object
By default, the execution context for an execution is global — which means if a code is being executed as part of a function, then this refers to a global object.

In NodeJS a object called global will be the value of `this`

The window object is the global object in the case of the browser. And in a NodeJS environment, a special object called global will be the value of this.

### Sources


* P. (2020, May 4). Understanding the “this” Keyword in JavaScript - Better Programming. Retrieved June 8, 2020, from https://medium.com/better-programming/understanding-the-this-keyword-in-javascript-cb76d4c7c5e8

* Arora, S. (n.d.). Understanding Execution Context and Execution Stack in Javascript. Retrieved June 8, 2020, from https://blog.bitsrc.io/understanding-execution-context-and-execution-stack-in-javascript-1c9ea8642dd0

* Zlatkov, A. (2017, August 10). How JavaScript works: an overview of the engine, the runtime, and the call stack. Retrieved June 8, 2020, from https://blog.sessionstack.com/how-does-javascript-actually-work-part-1-b0bacc073cf



