# Closures
Closures is an Javascript function which is bundled together with an nested function. From the inside function, you'll have access to the information that is declared outside of the function body. The inner function is the closure. This closure is usually returned so you can use the outer function’s variables at a later time.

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

The inner function `inside` is returned from the outer function `outside` before being executed. When `outside` is executing, it will get the variable `kid` and put it inside the `inside` function. In some languages would this not work, but in JavaScript, cause of the lexical environment, it would still work.


### Sources
- MDN. (Jun 6, 2021). Closures. Retrieved June 16, 2021, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
- Liew, Z. (2019, January 16). JavaScript Scope and Closures. Retrieved June 15, 2021, from https://css-tricks.com/javascript-scope-closures/