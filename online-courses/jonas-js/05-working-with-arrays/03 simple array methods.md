arrays are objects
prototypal inheritance

```js
/*
slice method - we can extract part of any array without changing the original array
original array is not mutated
returns a new array or a copy of the array
*/

'use strict'

let arr = ["a", "b", "c", "d", "e"];

// begin parameter - index where we will start extracting
// 2 means start at c all the way to end
// slice method will return a new array
arr.slice(2);
console.log(arr.slice(2));
// end parameter is not included
console.log(arr.slice(2, 4)); // length is end parameter minus beginning parameter
// start to copy from end of array
console.log(arr.slice(-2));
// last element
console.log(arr.slice(-1));
// negative end parameter
 console.log(arr.slice(1, -2));
// use slice to create a shallow copy of any array
console.log(arr.slice());
// when you want to chain methods you can use slice to create shallow copy then it is up to your preferences if you want [...arr] to create shallow copies in other situations
// splice will change the original array
// console.log(arr.splice(2)); // splice takes a part of the array and returns it
arr.splice(-1);
console.log(arr);
// do splice at position 1 and take 2 elements
arr.splice(1, 2);
console.log(arr);
// we usually just want to delete elements and we are not interested on what is removed
arr = ["a", "b", "c", "d", "e"];
const arr2 = ["j", "i", "h", "g", "f"];
console.log(arr2.reverse());
// reverse will change the original array
console.log(arr2);
const letters = arr.concat(arr2); // second array must be specified
console.log(letters); // concat doesn't mutate the original array
console.log([...arr, ...arr2]); // same as above and does not mutate any of the involved arrays
// it is up to preference if you will use concat or spread operator
console.log(letters.join(" - ")); // result is a string with separator specified
```