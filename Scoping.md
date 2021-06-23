# What does Scoping mean? 
Scope is the accessibility of variables, functions, and objects in some particular part of your code during runtime. In other words, scope determines the visibility of variables and other resources in areas of your code.

In the JavaScript language there are two types of scopes:

* Global Scope
* Local Scope

## Global Scope
When you have a variable declared outside of the function itself. so it means you can grab that variable form anywhere in your Javascript code. 

```javascript
let itsGlobal = 'Who is there?';

function knockKnock() {
console.log(itsGlobal);
}

knockKnock();
// console.log gives: Who is there?
```

## Local Scope
When you have a Local scope the variable is inside the function itself, this means that this variable is only available for this particular function. These variables are called a local variable. With javascript there are two kind of scopes inside the local scope, a block scope and a function scope.

### Block scope
If you have declared the variable inside the curly braces, you only can access the variables inside there.

```javascript
{
   const block = 'This is a block scope!';
   console.log(block);
}
// console.log gives: This is a block scope!
```

### Function scope

```javascript
function knockKnock() {
   const itsGlobal = 'Who is there?';
   console.log(itsLocal);
}

knockKnock();
// console.log gives: Who is there?
```


`let` allows you to declare variables that are limited to the scope of a block statement, or expression on which it is used.
`var` declares a variable locally or globally to an entire function regardless of the block scope.

### Sources
* Liew, Z. (2019, January 16). JavaScript Scope and Closures. Retrieved May 17, 2021, from https://css-tricks.com/javascript-scope-closures/

* MDN. (2020, February 12). Scope. Retrieved May 17, 2021, from https://developer.mozilla.org/en-US/docs/Glossary/Scope