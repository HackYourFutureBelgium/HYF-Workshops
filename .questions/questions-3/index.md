Q: What is the difference between `let` and `const`?

A: 
- "let" variable value could be changed. We could initialize a "let" variable without any value. E.g. :
```js
let myValue; // myValue === undefined
myValue = "My value";
myValue = 5;
```
- "const" variable could not be changed. We couldn't initialize a "const" variable without any value. E.g. :
```js
const myValue; // Throw an error.
const myValue = "My value";
myValue = 5; // Throw an error.
```



Remember to commit and push when you're finished!