let and const were introduced in ES6 so they are modern javascript

we use let keyword to declare variables that can change later (during the execution of program)

code1
let age = 30;
age = 31; // reassigning a value to a variable or mutate the age variable

when we need to mutate a variable, that's a perfect use case for using let and also for the case of using empty variables (for declaring all variables as empty at the top of file and assigning values later based on conditions)

we use the const keyword to declare variables that are not supposed to change at any point in the future
the value in a const keyword cannot be changed

code2

const birthYear = 1991;
birthYear = 1990; // error

const create a variable that we can't reassign or an immutable variable (a variable the can't be mutated)
we can't declare empty const variables

code3
const job; // error

when using const, we need an initial value

const does not define a constant value
const defines a constant reference to a value

always use const if you are sure that the value won't change
changing variables introduces a potential to create bugs
always use const by default and let when you're sure that the value of the variable needs to change at some point in your code

var - it is the third way of declaring variables but this one should actually be completely avoided
var is the old way of defining variables prior to ES6
var is just like let

code4
var job = "programmer";
job = "teacher"; // we can change the value later

let is block scoped
var is function-scoped

this does not create a variable in the current scope, javascript will create a property on the global object
```jsx
lastName = "Schmedtmann"; // this does not declare a variable so don't use this
console.log(lastName);
```

always declare variables properly by using let or const