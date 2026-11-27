# 13-truthy-and-falsy-values

truthy-and-falsy-values

falsy values are values that are not exactly false but will become false when we try to convert them into a boolean
5 falsy values are zero, empty string, undefined, null and not a number

0
""
undefined
null
NaN

everything else are so called truthy values or values that will be converted to true for example
any number that is not zero or any string
that is not an empty string will be converted to true
when we attempt to convert them to a boolean

code 1

console.log(Boolean(0)); // zero -> false
console.log(Boolean(undefined)); // undefined -> false
console.log(Boolean("Jonas")); // string -> true
console.log(Boolean({})); // empty object -> true

Boolean() function is not a function that is used all the time
boolean conversion is always implicit, not explicit
it is always type coercion that javascript does automatically behind the scenes

when exactly does javascript do type coercion to booleans
it happens in two scenarios
first, when using logical operators
and second, in a logical context, like for example in the condifion
of an if else statement

code 2

// else will execute
const money = 0;
if(money) { // javascript will convert this value into a boolean
console.log("Don't spend it all");
} else {
console.log("You should get a job!");
}

code 3

// if portion will execute
const money = 100;
if(money) { // javascript will convert this value into a boolean
console.log("Don't spend it all");
} else {
console.log("You should get a job!");
}

code 4

let height;

if(height) {
console.log("YAY! Height is defined");
} else {
console.log("Height is UNDEFINED");
}

We just want to know if height is defined or not.

code 5

let height = 100;

if(height) {
console.log("YAY! Height is defined");
} else {
console.log("Height is UNDEFINED");
}

There is a bug when height got a zero value. It is defined as zero but output is undefined.

let height = 0;

if(height) {
console.log("YAY! Height is defined");
} else {
console.log("Height is UNDEFINED");
}