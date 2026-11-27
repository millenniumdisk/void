value types

types

converting between types

string to number

number to boolean

type conversion
type coercion

type conversion - manually convert from one type to another, we explicitly want to convert from one type to another
type coercion - javascript automatically converts types behind the scenes for us but it happens implicitly, completely hidden from us

input fields (html) from webpage are strings

code 1

const inputYear = "1991";
console.log(Number(inputYear), inputYear); // built-in function to conver string to number but original variable's value is not changed
console.log(inputYear + 18); // concatenates 18 to "1991"

code 2

const inputYear = "1991";
console.log(Number(inputYear), inputYear);
console.log(Number(inputYear) + 18); // 2009

what if we try to convert a string to a number but the string is not a number

code 3

const inputYear = "1991";
console.log(Number(inputYear), inputYear);
console.log(Number(inputYear) + 18); // 2009

console.log(Number('Jonas')); // we get NaN or not a number or invalid number which is the result of a failed conversion from string to number (even if typeof of NaN is number, it is an invalid number)

we get NaN when an operation involving numbers fails to give us a new number

code 4
console.log(String(23), 23); // String() function is used to convert numbers to strings

javascript can only convert to 3 types, to number, to string and to number
but we can't convert to undefined or to null

booleans behave in a special way

type coercion happens when an operator is dealing with two values that have different types
so javascript will then, behind the scenes, convert one of the values to match the other value so that in the end the operation can be executed

code 5

console.log("I am " + 23 + " years old");

type coercion also happens in template literals

not all operators do type coercion to string

code 6

console.log("23" - "10" - 3); // the minus operator triggers the opposite convertion where strings are converted to numbers
console.log("23" - "10" - 3); // concatenated
console.log("23" * "2"); // converted to numbers
console.log("23" / "2"); // converted to numbers

code 7

let n = "1" + 1; // 11 string
n = n - 1;
console.log(n); // n is 10

clear console by pressing stop icon in browser

code 8
2+3+4+"5" // string 95
"10" - "4" - "3" - 2 + "5" // string 15