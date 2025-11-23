# Code comprehension

Remember to **preview a markdown file** on your computer you can do:
Ctr + Shift + V (Windows/Linux) or CMD + Shift + V (Mac)

Consider the code in this program below:

```js
function calculateSum(a, b) {
  return a + b;
}

function logSum(a, b) {
  console.log(a + b);
}

const result1 = calculateSum(10, 32);
const result2 = logSum(10, 32);
```

a) what will `result1` evaluate to? Explain your answer
b) What will `result2` evaluate to? Explain your answer
c) Try to summarise the main difference between `logSum` and `calculateSum`


- b. A number (the result of the argument's addition).
- c. Undefined.
- - `result1` return the result of the argument's addition : result1  = 42.
- - `result1` return nothing just execute the console.log function.
