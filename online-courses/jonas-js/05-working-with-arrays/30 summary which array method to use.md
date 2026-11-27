30 array methods

```js
// to mutate original array

// add to original array
// add an element to the original array
// end
.push() 
// start
.unshift()

// remove an element from original array
// end
.pop()
// start
.shift()
// any
.splice()

// others
.reverse()
.sort()
.fill()
// the above should usually be avoided because they change the array and javascript is leaning to more functional non destructive approach
// where instead of mutating the original data structures, we simply create new ones

// a new array based on the original array
// same length as original
// loop over the array
.map()
// filtered using a condition
.filter()
// taking a portion of the original array
.slice()
// one of the element is different
// with one element replaced
.with()
// flattening
.flat()
.flatMap()

// doesn't change the original array
// reversed
.toReversed()
// sorted
.toSorted()
// with deleted items
.toSpliced()
// joining two arrays
.concat()

// get an array index
// based on value
.indexOf()

// can search for an element in the array based on a test condition that we provide in the callback function
.findIndex()
.findLastIndex()

// get an array element
// if we want to get the element based on a test condition
.find()
.findLast()

// if we know the position of element
// same as using square brackets to access element in array
// based on position
.at()

// returns a boolean value
// good for if statement or ternary operator
// want to know if an array includes a certain element or not
// we can test whether an array contains a single value
// based on value
.includes()

// we can specify a test condition based on a callback
// based on test condition
.some() // at least one of the elements satisfy the condition to get true
.every() // all elements satisfy the condition to get true

// turn an array into a string
// get a new string
// based on a separator
.join()

// reduce the entire array to just one value
// want to transform a value
// based on accumulator
// boil down array to single value of any type: number, string, boolean or even a new array or object
.reduce()

// we just want to loop over an array without producing any new value
// doesn't create new array
// doesn't create new value
// want to just loop an array
// based on callback
// does not create a new array, just loops over it
.forEach()

// want to group an array by categories
// function
// not an array method
Object.groupBy()

// we pass in a desired length and a map callback to fill up the new array
// creating a new array from scratch
// preferred way of creating a new array
Array.from()

// create array with array constructor and pass the number of empty elements that the array should have
// fill the array with fill method
// creating a new array from scratch with n empty positions (use together with fill method)
new Array(n)

// want to join 2 or more arrays into a brand new one
[...arr1, ...arr2]

// we want to get all the unique values of an array
// spread the result in a brand new array
// creating a new array containing unique values from arr
[...new Set(arr)]

// if we want to find all elements that are present in two arrays
// convert them to sets, use intersection method on the set and spread the result into a brand new array
// creating a new array containing unique elements that are present in both arr1 and arr2
[...new Set(arr1).intersection(new Set(arr2))]
```