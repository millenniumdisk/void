```js
"use strict";

const arr = [23, 11, 64];
console.log(arr[0]);
console.log(arr.at(0)); // same as above
// if we don't know length and we want the last element
console.log(arr[arr.length - 1]);
// we can get a copy of the original array with slice
// we need to add [0] because slice will return an array
console.log(arr.slice(-1)[0]);
// get last element
console.log(arr.at(-1)); // at is better when getting last element because it is shorter and easier
console.log(arr.at(-2));
// method chaining = use at method
// it is up to you if you use the old ways of getting an item from array instead of at method
// at works on strings
console.log("jonas".at(0));
console.log("jonas".at(-1));
```