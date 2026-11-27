value can be an object or a primitive data type (everything else)
if a value isn't an object, it is automatically a primitive data type

```jsx
// object
let me = {
name: "Jonas"
};
```

```jsx
// primitive data types
let firstName = "Jonas"
let age = 30;
```

there are 7 primitive data types

1. number data type - for decimals and integers
numbers are called floating point number which means they always have
decimals even if we don't see them or don't define them

code3
let age = 23;

23 value is like having 23.0

1. string - sequence of characters
they are just used for text
always put them in quotes (can be single quotes or double quotes but not mixed)
2. boolean - logical type (can only be either true or false)
used for taking decisions

code4
let fullAge = true;

1. undefined - value taken by a variable that is not yet defined (undefined means empty value)
a variable that is not assigned a value

code5
let children;

1. null - also means empty value but is used in different circumstances
2. symbol (introduced in ES2015) - it defines a value that is unique and cannot be changed
3. BigInt (starting in ES2020) - for integers that are too large to be represented by the number type

javascript has dynamic typing

dynamic typing - we do not have to manually define the data type of the value stored in a variable
data types are determined automatically (assigning a new value with a different data type to the same variable is legal)

in javascript, it is the value that has type, not the variable

variables simply store values that have a type

comments can be used to describe what the code is doing or deactive a part of a code because commented lines are ignored by the interpreter / compiler

code6
// single line
/* multi line */

typeof - an operator like + or - that can show the type of a value (it returns a string)

code7

let javascriptIsFun = true;
console.log(javascriptIsFun);

console.log(typeof true);
console.log(typeof javascriptIsFun);
console.log(typeof 23);
console.log(typeof "Jonas");

javascriptIsFun = "YES!" // change value of a declared and initialized variable

let year; // empty variable
console.log(year); // value is undefined
console.log(typeof year); // type is also undefined
year = 1991;
console.log(typeof year) // type is now number

// this is a bug where value and type should be null but it is not
console.log(typeof null) // this should be null but it returns object as result