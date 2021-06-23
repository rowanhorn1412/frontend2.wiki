# Closures
Closures is an Javascript function which is bundled together with an nested function. From the inside function, you'll have access to the information (variables) that is declared outside of the function body. The inner function is also called a enclosing function. This enclosing function is usually returned so it means that a closure gives you access to external functions and is only created when a function is created. Because of this closure and scope goes together.

Below is a example of a closure:
```javascript
function outside () {
  const kid = `I wanna see the outside!`

  function inside() {
    console.log(kid)
  }

  return inside
}

outside() // I wanna see the outside!
```

The inner function `inside()` is returned from the outer function `outside()` before being executed. When `outside()` is executing, it will get the variable `const kid` and put it inside the `inside()` function.  In some languages would this not work, but in JavaScript, cause of the lexical environment, it would still work.

below is a example of a closure concerning the lexical environment:
```javascript
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12
```

The `makeAdder(x)` function is in this case a function factory, which means that it can create functions that can add a specific value to their argument (in this case that is `(x)` ). The function factory above `makeAdder(x)` creates 2 functions. `makeAdder(5)` adds 5 to its argument and `makeAdder(10)` which adds 10 to its argument.

var add5 and var add10 are both closures with the same function body definition, but they have different lexical environments.
`add5` is x = 5 `add10` is x = 10


## What is the use of closures?
The use of closures is almost the same as the use of Scope. With closures you have more control over the accessibility of variables, this causes for more security within.

### Sources
- MDN. (Jun 6, 2021). Closures. Retrieved June 16, 2021, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
- Liew, Z. (2019, January 16). JavaScript Scope and Closures. Retrieved June 15, 2021, from https://css-tricks.com/javascript-scope-closures/