# JavaScript Notes

## Program Flow
Code is executed from top to bottom.

## Reserved Keywords
There are a number of reserved keywords in JS like `name`, `var`, etc.

## Variable
We can store values in variables and then later reference or use the variable which will let us use the value stored inside.

## Rules For Naming Variables
- JavaScript is case sensitive so use the correct case (`fruit` and `Fruit` are two different variable names).
- A variable name can contain numbers.
- A variable name can contain letters.
- A variable name can contain underscores (`_`).
- A variable name can contain a dollar sign (`$`).
- Global variables should have a unique name.
- Local variables can have the same name.
- Words in a variable name can't be separated with a whitespace.
- It is illegal for a variable name to start with a number.
- A variable name can't contain special characters (there are a few exceptions).
- A variable name can't match a reserved keyword.
- Variable names should be descriptive (not a strict requirement but is good practice).

## Syntax Error
Syntax errors usually appears when there's a typo error.

## Data Types
There are many different data types or types.
- Primitive
- Object

## Value
A value can have different data types or types depending on the type of data we want to store.
- A value can be an object.
- A value can be a primitive value.

## Primitive Value
A value is a primitive value if it is not an object.

## List Of Primitive Data Types
- Number
- String
- Boolean
- Undefined
- Null
- Symbol
- Big Int

## Number
Numbers are always floating point numbers in JS (`44` is the same as `44.0`).

## Floating Point Number
A number with a decimal point like `18.56`.

## String (Literal)
A combination of characters. Must be enclosed in single quotes or double quotes.

## Boolean
Only have one value out of two possible values of `true` or `false` (`1` or `0`).

## Undefined
The value a variable will have if that variable is not yet defined (`let capacity;`) which is like an empty value.

## Null
Can also mean as an empty value.

## Symbol
A value that is unique and can't be changed.

## Big Int
Large integers that can't be stored in number data type.

## Dynamic Typing
In JS, we don't need to tell the data type of a variable when creating them. It will automatically be discovered depending on the type of the value. It is the value that got the type and not the variable. We can also put one type in a variable first like number and later put a different type like string in the same variable.

## Single Line Comment
Ignore one line.
`// this is a comment`

## Multi Line Comment
Ignore multiple lines.
`/* */`

## List Of Ways To Declare Variables
- `let`
- `const`
- `var`

## Mutate
Changing the value of a variable.

## Let
Block scoped (only available in the block the variable is defined in). Used on variables that will change in value. We can declare empty variables or variables without a value (`let counter;`).

## Reference
An address or location in memory where a value is stored.

## Const
- A variable with a constant reference.
- Must be initialized with a value while declaring it.
- Can't be assigned a new value later on (immutable variable).

## Var
Function scoped (will be available in the function body the variable is defined in). Old way of declaring variables. Similar to `let`.

## Declare Multiple Variables
Use a comma (`,`) to declare multiple variables.
`let a, b;`

## Multiple Assignment Operators
`x = y = 5;`

## Operator
Transforms or combines values.

## Arity Categories
Arity depends on the number of arguments or operands a function or operator will need to perform its operation.
- Nullary
- Unary
- Binary
- Ternary
- Polyadic

## List Of Unary Operators
Takes one operand.
- Type Of
- Unary Plus
- Unary Negation
- Increment
- Decrement
- Logical NOT
- Bitwise NOT
- Delete
- Void

## Binary Operator
Takes two operands.

## Ternary Operator
The conditional operator takes three operands.

## List Of Operator Categories
- Arithmetic
- Assignment
- Comparison
- Logical
- Bitwise

## Arithmetic Operators
- Addition
- Subtraction
- Multiplication
- Division
- Remainder
- Exponentiation
- Increment
- Decrement
- Unary Negation
- Unary Plus

## Asignment Operators
- Assignment
- Addition Assignment
- Subtraction Assignment
- Multiplication Assignment
- Division Assignment
- Remainder Assignment
- Exponentiation Assignment
- Left Shift Assignment
- Right Shift Assignment
- Bitwise AND Assignment
- Bitwise OR Assignment
- Bitwise XOR Assignment
- Logical AND Assignment
- Logical OR Assignment
- Nullish Coalescing Assignment

## Comparison Operators
Produces boolean values (`true` or `false`).
- Loose Equality
- Loose Inequality
- Strict Equality
- Strict Inequality
- Less Than
- Greater Than
- Less Than Or Equal
- Greater Than Or Equal

## Logical Operators
- Logical AND
- Logical OR
- Logical NOT
- Double NOT
- Nullish Coalescing

## Type Of Operator
Returns a string. Shows the type of a value. When used on a `null` value, it will return object. This is a bug since it should return `null`.
`console.log(typeof true);`

## Concatenate Strings
Use `+` to join two strings.

## Template Strings
A better and easier way to join two strings instead of using `+` to concatenate two strings. Enclose template strings in backticks to use them. Variables can be used inside them. Use `${}` to enclose variables. Expressions can be inserted instead of variables. Use template strings to write multi line strings. Just press enter inside the backticks to create a new line.

## Order of Operator Precedence

## Type Coercion
Convert the type of a value to another type.

## List Of Control Structures
Control structures can be stacked and nested to change program behavior.
- Sequential Structure
- Selection Structure
- Iteration Structure
- Jump Structure

## Sequential Structures
The normal program flow execution is from top to bottom. Statements that don't disrupt the flow can be sequence statements.

## List Of Selection Structures
- If
- Else If
- If Else
- Switch

## List Of Iteration Structures
- While
- Do While
- For

## List Of Jump Structures
- Break
- Continue
- Return
- Throw

## If Statement
Condition can be a boolean value. Execute block if condition is true.

## If Else Statement
If true, execute first block. When false, execute the second block.

## List Of Type Conversions
- Explicit
- Implicit

## Explicit Conversion (Type Casting)
JS can only convert to three types. To a number, string or boolean. Manual type conversion. Rarely used. When we want to convert a string from an input in a web page and use that string as a number for calculations. Not converting will result in a string concatenation if `+` is used.

Use number function which will return a new value and the argument won't be modified. Will return `NaN` if argument is not a number or an invalid number (`typeof` of `NaN` is `number`).

Get a number.
`Number()`

Get a string.
`String()`

Get a boolean. Rarely used.
`Boolean()`

## Implicit (Type Coercion)
Automatic type conversion. Happens when two values have two different types and there is an operator. JS will convert one value to match the other. Not all operators use type coercion to string (`-`, `*` and `/` will convert strings to numbers). JS will convert values to boolean implicity when using logical operators or when using conditions inside an if statement, etc.

## Falsy Values
Values that are not false but will become false when converted to boolean.
- Zero
- Empty String
- Undefined
- Null
- Not A Number

## Truthy Values
Everything else that is not a falsy value (non-zero value, non-empty string, empty object, etc).

## Strict Equality Operator
Doesn't do type coercion. Always use strict equality operator instead of loose equality operator.

## Loose Equality Operator
Does type coercion. A string will be converted to a number when compared to a number.

## Strict Not Equal
`!==`

## Loose Not Equal
`!=`

## Logical Operators
`||`, `&&` and `!` are logical operators.

## Inline Script
Put `<script>` as the most bottom part inside the `head` element of the HTML file. The JS code will be inside `<script>`.
```html
<script>
    console.log("Yesterday was raining");
</script>
```

## External JavaScript File
Create a new file with the name `script.js`. Put `<script>` inside `body` as most bottom part in the HTML file.
```jsx
<script src="script.js"></script>
```

## Comments
Ignored by the compiler / interpreter. Used for labels / descriptions.

### Single Comment
```jsx
// this is a comment
```

### Multi Line Comment
```jsx
/*
    this
    is a
    multi line comment
*/
```

## Alert
Show a pop up dialog box.
```jsx
alert("JavaScript is FUN!");
```

## Declare A Variable
Declare and definition can be used interchangeably. Declare can mean creating a variable (but it is specifying the name). Definition means allocating memory to the variable.
```jsx
let student1 = "Dylan";
```

## Let
Block scoped. Used for a variable which can have a different value later.
```jsx
let js = "amazing";
```

## Const
Used for a variable which won't change later on. It is used to assign an unchangeable reference. Must be initialized with a value at creation. We can change a part of a variable if it is an object but changing the whole object isn't allowed.
```jsx
const number1 = 28;
```

## Var
Function scoped. The old way of creating variables. Similar to `let`. `var` still behaves differently from `let`.
```jsx
var age = 68;
```

## Type Of
Returns a string. Used for getting the type. Will return `object` because of a bug when used on `null`.
```jsx
const value1 = 76;
const value2 = typeof value2;
```

## Data Types
Values have data types. The type can be an object data type or a primitive data type. If a value isn't an object, it is a primitive.

### Primitive Data Types
#### Number
#### String
#### Boolean
#### Undefined
#### Null
#### Symbol
#### Big Int

## Template Literals
```jsx
const message = `this is a
string which is
made up of multiple lines`;
const number1 = 56;

console.log(`The value is: ${number1}`);
```

## Order Of Operator Precedence

## Operators
### Addition
### String Concatenation
### Subtraction
### Multiplication
### Division
### Assignment
### Addition Assignment
### Exponentiation
### Increment
### Decrement
### Greater Than
### Less Than
### Greater Than Or Equal
### Less Than Or Equal
### Strict Equality
### Loose Equality
### Strict Not Equal
### Loose Not Equal

## Logical Operators
### AND
### OR
### NOT

## Statements

## Expressions

## Conditional Operator

## If
```jsx
const number1 = 20;

if(number1 > 0)
    console.log("Value is greater than zero");
```

## IF Else
```jsx
const age = 18;

if(age >= 18)
    console.log("You can drive");
else
    console.log("You can't drive");
```

## Type Conversion
### Explicit
### Implicit (Type Coercion)

## Falsy Values
Values that will turn zero when converted to boolean:
- Zero
- Empty String
- Undefined
- Null
- Not A Number

## Truthy Values
Truthy values will become one when converted to boolean. Other values that are not falsy values are truthy values. Numbers that are non-zero values, non-empty strings, etc. are truthy values.

## Switch

## Strict Mode
Always put at the top.
```jsx
"use strict";
```

## Function
### Function Declaration
Function declarations can be called before the function is defined (hoisting). Function declaration is used to create a function.
```jsx
function displayMessage() {
    console.log("Yesterday was raining");
}

displayMessage();
```

Function with a parameter.
```jsx
function getSquare(number) {
    const result = number * number;
    return result;
}

let answer = getSquare(4);
console.log(`Answer: ${answer}`);
```

Function with two parameters.
```jsx
function addTwoNumbers(num1, num2) {
    return num1 + num2;
}

const output = addTwoNumbers(5, 22);
console.log(`Output: ${output}`);
```

### Function Expression
To create a function with a function expression, don't add a function name (anonymous function). Store the function in a variable and that variable will become the funciton. Function is a value and can be stored in variables.

```jsx
const getAge = function (birthYear) {
    const value = 2084 - birthYear;
    return value;
}

const age = getAge(1990);
console.log(`Age: ${age}`);
```

### Arrow Functions
There is no `this` keyword in arrow functions. A function expresion that returns a value implicitly so `return` is not needed if there is only one line of code. Short since curly braces are not needed if function body is only one line.
```jsx
const final = birthYear => 2097 - birthYear;
console.log(final);
```

```jsx
const myFunction = num1 => {
    const result = num1 * num1;
    return result;
}

console.log(myFunction(5));
```

```jsx
const foo = (num1, num2) => {
    const result = num1 * num2;
    return `Result is ${result}`;
}

console.log(foo(34, 64));
```

## Arrays
A data structure. A special object. Used for ordered data. Order of items is important. We can put values in arrays and then reference them later. Two most important data structures are arrays and objects. Arrays can hold as much and any type of value as we want. Expressions or function calls can be placed inside `[]` when accessing array items. We can change a part of an array even if it is created with `const` because it is not a primitive value (immutable). We can do this because of what happens in memory when storing values. Arrays can hold different types.

Create an array with literal syntax.
```jsx
const fruits = ["apple", "orange", "grapes"];
console.log(fruits[0]); // first element
```

Another way of creating an array.
```jsx
const transactions = new Array(21.56, 64.88, 93.12);
console.log(transactions.length); // get size of array with a property

const index = transactions.length - 1;
console.log(transactions[index]); // get last item

transactions[1] = 100.23; // change second element;
console.log(transactions[1]);
```

Array is const so changing the whole thing is not allowed.
```jsx
const todos = ["read a book", "buy groceries", "study web development"];
todos = ["walk the dog", "feed the cat"];
```

```jsx
const firstName = “Jonas”;
const friends = ["Edward", "Max"];
const jonas = [firstName, “Schmedtmann”, 2037 - 1991, “teacher”, friends]’

console.log(jonas);
```

## Array Methods

### Push Method
Add element to the end of array. Changes the original array. Returns length of new array.

Push an element.
```jsx
const friends = [”Michael”,  “Steven”, “Peter”]
friends.push(”Jay”);
```

If we want to get new length. Rarely used.
```jsx
const newLength = friends.push(”Jay”);
```

### Unshift Method
Add an element to the start of array. Changes the original array. Returns the length of the new array.
```jsx
friends.unshift("Mav");
```

## Pop Method
Remove the last element in the array. Changes the original array. No argument is needed. Returns the removed element.
```jsx
friends.pop();
```

```jsx
const item = friends.pop();
```

## Shift Method
Remove the first element in the array. Changes the original array. No argument is needed. Returns removed element.
```jsx
friends.shift();
```

## Index Of
Shows the index of element. We will get `-1` for an element not in array.
```jsx
const contacts = ["Eve", "Gregory", "Lewis"];
console.log(contacts.indexOf("Gregory")); // index is 1
console.log(contacts.indexOf("Jay")); // output is -1
```

Includes method is more modern and more useful. Returns `true` if element is in array or `false` when it is not. Uses strict equality.
```jsx
console.log(contacts.includes("Gregory")); // index is 1
console.log(contacts.includes("Jay")); // output is -1
```

The method can be used in an if statement.
```jsx
if (contacts.includes("Paul"))
    console.log("Peter is in contacts");
```

## Objects
Another data structure. Can hold different types. Used for unstructured data. We define key value pairs. Variable name (property) is the key. Value can be any type. Any expression can be placed as value. We group different values that belong together. Order of values is not important.

### Dot Notation
Create object with object literal syntax. Dot notation is used with dot operator.
```jsx
const jonas = {
    firstName: “Jonas”, 
    lastName: “Schmedtmann”,
    age: 2037 - 1991,
    job: “teacher”,
    friends: [”Michael”, ”Peter”, ”Steven”]
};

console.log(jonas.lastName);
```
### Brackets Notation
Any expression can be used with brackets notations to get the property.
```jsx
console.log(jonas["lastName"]);
```

Get `firstName` with an expression.
```jsx
const nameKey = “Name”;

console.log(jonas[”first” + nameKey]);
```

Undefined is the value returned when trying to access a property that doesn't exist. It can be used in an `if else`.
```jsx
const interestedIn = prompt(”What do you want to know about Jonas? Choose between firstName, lastName, age, job and friends”);

if(jonas[interestedIn]) {
    console.log(jonas[interestedIn]);
} else {
    console.log(”Wrong request!”);
}
```

### Create A New Object Property
Expressions can also be used while adding properties.
```jsx
jonas.location = "Portugal";
jonas["twitter"] = "@jonasschmedtman";
```

### Object Methods
Since functions are values, we can add functions to objects as key value pair. Function declaration can't be added to an object.
```jsx
const jonas = {
firstName: “Jonas”, 
lastName: “Schmedtmann”,
birthYear:1991,
job: “teacher”,
friends: [”Michael”, ”Peter”, ”Steven”],
hasDriversLicense: true,
    calcAge: function (birthYear) {
        return 2037 - birthYear;
    }
};

console.log(jonas.calcAge(1991));
console.log(jonas["calcAge"](1991));
```

## This Keyword
The `this` variable is equal to the object that is calling the method.
```jsx
const jonas = {
firstName: “Jonas”, 
lastName: “Schmedtmann”,
birthYear:1991,
job: “teacher”,
friends: [”Michael”, ”Peter”, ”Steven”],
hasDriversLicense: true,
    calcAge: function () {
        console.log(this);
        return 2037 - this.birthYear; // reference the object itself
    }
};

console.log(jonas.calcAge());
```

```jsx
const jonas = {
    firstName: “Jonas”, 
    lastName: “Schmedtmann”,
    birthYear:1991,
    job: “teacher”,
    friends: [”Michael”, ”Peter”, ”Steven”],
    hasDriversLicense: true,
    calcAge: function () {
        return 2037 - this.birthYear;
    },
    getSummary: function() {
        return `${this.firstName} is a ${this.calcAge()}-year old ${job}, and he has ${this.hasDriversLicense ? "a" : "no" driver\'s license" }`;
    }
};

console.log(jonas.calcAge());
console.log(jonas.age());
console.log(jonas.getSummary());
```

## For Loop
Loop for as long as the condition is true.
```jsx
for(let x = 0; x < 3; x++) {
    console.log("Yesterday was raining");
}
```

## Continue
Exit the current iteration of the loop and then continue the next iteration.
```jsx
continue;
```

## Break
Exit the whole loop regardless of the condition.
```jsx
break;
```

## Math Object
JS gives this object and it got many useful methods in it.

## Math Trunk
Remove the numbers after the decimal point in a number with decimal.
```jsx
Math.trunc(45.58);
```

## Math Random
Generate a random number from `0` to `1`. The output can have a decimal.
```jsx
Math.random();
```

## While Loop
Continue to loop while the condition is true.
```jsx
let x = 0;
while (x < 3) {
    console.log("Yesterday was raining");
    x++;
}
```

Generate a number from 1 to 6. We multiply to 6 since we only get 0 to 1 and we remove the decimal so we only get 0 to 5 but if we add 1 then we get 1 to 6.
```jsx
let dice = Math.trunc(Math.random() * 6) + 1);

while(dice !== 6) {
    console.log(dice);
    dice = Math.trunc(Math.random() * 6) + 1);
}
```

## Document Object
The `document` object is used to access HTML elements.

## Select Element With Query Selector Method
A method in `document`. Accepts a string as an argument. Returns the element. The string is the same selector used in CSS. The string should start with a `.` if it is a class then the class name. Use `#` if it is an ID.
```jsx
const element1 = document.querySelector(".message");
console.log(element1); // get the HTML code or element
```

Selecting an element can be done dynamically. `playerNumber` can be the number of the current player.
```jsx
document.querySelector(`.player-${playerNumber}`);
```

No `.` is needed when selecting only with element selector like `body` element.
```jsx
const bodyElement = document.querySelector("body");
```

## Text Content Property
Get the text inside the HTML element.
```jsx
const elementText1 = document.querySelector(".message").textContent;
console.log(elementText1); // get the content of the HTML element
```

## DOM (Document Object Model)
Structured representation of HTML elements. Used to get the elements and styles and change them. The DOM is automatically created in a tree form by the browser when the HTML page loads. Each HTML element is an object or element node in the tree. The DOM also has nodes for all text, comments, etc. Whatever is in the HTML document, should be in the DOM. DOM and DOM methods are part of APIs and not of JS. APIs are written in JS and are like libraries browsers implement and we can access with JS. There are more other APIs like timers, fetch API, etc.

## Change Content Of Element
Change text content inside the element.
```jsx
document.querySelector(".message").textContent = "Correct Number!";
```

Changing the text content of the element by using a number value. Number value will become string in the element.
```jsx
document.querySelector(".number").textContent = 17;
```

## Value Property
Get value in an input field element. The value returned will be a string type. It will return nothing if there is nothing in the input.
```jsx
console.log(document.querySelector(".guess").value);
```

We can also set values.
```jsx
document.querySelector(".guess").value = 23;
```

## Event
Something that happens in the page. It can be a mouse click, mouse movement, key press, etc.

## Event Listener
An event listener waits for an event to happen and then reacts to it. Use the `addEventListener` method on the element. There are many ways to listen to events in JS. First argument is the type of event which can be `"click"`. Second argument is what the event listener will do when the event happens. We need to define a function for the second argument. That is the function that will execute when the event happens and the function is the event handler. Second argument is a function value. `addEventListener` attaches an event handler on the element. The function in second argument is not called. It is only called when the event happens. The function body of the second argument function value can be more than one line of code. When the event handler got no name, it is an anonymous event handler.
```jsx
document.querySelector(".check").addEventListener("click", function () {
    console.log(document.querySelector(".guess").value);
});
```

## Data
The data should be in the code and not read from the DOM. When the data is in the code, it can be updated and then displayed on the web page. If the data is only read from the DOM the program won't know the data at all times. The data can be stored in a state variable.

## Style Property
We can access an element's CSS properties by using the `style` property on the element.
```jsx
bodyElement.style.backgroundColor = "#60b347";
```

## Property
The property of an element is combined in JS and isn't written using kebab case like in `backgroundColor` property. When setting values to properties of elements, the value should be a string like `"#60b347"`. We are using inline styles to change the CSS properties of elements.
```jsx
bodyElement.style.backgroundColor = "#60b347";
```

When setting values to properties of elements, the value should be a string like `"#60b347"` even if the unit used in CSS is in pixels, rem, etc.
```jsx
hiddenRandomNumberTextBox.style.width = "15rem";
```

## UI Component
A part of a website like modal / overlay that will occupy the whole page. Manipulating classes is the main way of manipulating webpages. It is because a class can contain many styles. Not manipulating classes means we need to add many styles manually with JS.

## Query Selector All Method
Returns a node list which is like an array but is not an array. We can loop in the node list.
```jsx
const showModalButtonArray = document.querySelectorAll(".show-modal");

for (let x = 0; x < showModalButtonArray.length; x++) {
    console.log(showModalButtonArray[x]);
}
```

## Class List
Class list got methods used to remove one or more classes from an element, add classes and a checker if an element contains a class or not. The argument is the name of the class so `.` is not needed.
```jsx
modalElement.classList.remove("hidden");
```

## Remove Method
Remove a class from the element. It is ok to remove a class even if it is not in the element.
```jsx
modalElement.classList.remove("hidden");
```

We can use `,` to add more classes to remove from the element.
```jsx
modalElement.classList.remove("hidden", "highlighted");
```

## Add Method
Add a class to the element. Adding classes is ok even if they are already in the element.
```jsx
modalElement.classList.add("hidden");
```

## Contains Method
Checks if the class is in the element.
```jsx
modalElement.classList.contains("hidden");
```

## Key Press Event
Key press event is a global event because it doesn't only happen on one element. Global events are usually used on the whole document. There are three types of events for the keyboard: `keydown` (usually used and happens right away when key is pressed), `keypress` (happens continuously as key is hold down), `keyup` (when key is no longer pressed). JS will create an object of the event that we can access in the event handler.

Listen to all keys being pressed in the whole document.

Show the event object generated when the event happens by accessing the event named `e`. Other names can be used for the event instead of `e`.
```jsx
document.addEventListener("keydown", function(e) {
    console.log(e);
});
```

## Key Property
The event object got a key property if we listen to all key presses.
```jsx
document.addEventListener("keydown", function(e) {
    console.log(e.key);
});
```

## Select Element With ID
Argument is a string which is the ID name and there should be no `.` or `#` in the string.

Select the element with the ID. A little bit faster than querySelector.
```jsx
const score1 = document.getElementById("score--1");
```

## Source Property
Change the `src` to change the image.
```jsx
diceImage.src = `dice-${randomNumber}.png`;
```

## Toggle Method
If the class is in the element, remove it. If the class is not in the element then add it.
```jsx
firstPlayer.classList.toggle("player--active");
```

## High Level Programming Language
JS is a high level programming language because of abstraction.

## Garbage Collection
JS got garbage collection so there is no need to worry about allocating memory manually. It removes old unused objects from the memory.

## Machine Code
Code written only in 1s and 0s. Not human readable.

## Interpreted / Just In Time Compiled
Convertion from JS code to machine code happens inside the JS engine.

## Multi Paradigm
JS can be used in different paradigms (procedural, OOP, functional programming, etc.) which can be classified in imperative or declarative. 

## Procedural Programming
Organizing code in a linear way with some functions in between.

## Prototype Based Object Oriented
Almost everything in JS are objects except primitive values.

## Prototype
The blueprint that contains methods. Because of prototype, we can create objects.

## Prototypal Inheritance
The objects will inherit the methods from the prototype.

## First Class Functions
JS is a language with first class functions. First class functions is where functions are treated like variables. We can pass functions to functions and return functions from functions. With this, we can use functional programming.

## Dynamically Typed
In JS, we don't need to tell the data type of a variable when declaring it (no data type definitions). The data type becomes known when the JS executes the code (runtime). Data types of variables can change when assigning a value.

## Concurrency Model
Concurrency model is how the JS engine handles multiple tasks at the same time. JS runs in one single thread so it can only do one thing at a time.

## Thread
A set of instructions that is executed at the computer's CPU. The thread is where our code is executed.

## Non Blocking Event Loop
If there is a long task like fetching data from a remote server, it will block the single thread. But we want a non blocking behavior. Event loop makes non blocking behavior possible. Event loop takes long tasks, executes them in the background and puts them in the main thread once they are finished.

## JavaScript Engine
Program that executes JS code. Every browser got its own JS engine. Google got V8 engine. V8 engine also powers JS runtime node JS for building server side applications with JS outside of a browser. A JS engine always contains a call stack and a heap.

## Call Stack
It is where JS code is executed in with execution contexts. Execution contexts will stack to know what to execute next. The one on top is the one running. After execution, execution context will be removed and execution will got back to the previous execution context. Pushing is adding while pop is removing an execution context in the call stack. Popped execution context might still be in memory or heap.

## Heap
Unstructured memory pool that stores all the objects that the JS application needs. Objects in memory.

## Compilation
The whole code is converted to machine code. A portable file is created.

## Interpretation
An interpreter will run through the code and execute it line by line on the fly. Code is read and executed at the same time. Conversion to machine code happens right before execution and not ahead of time. Interpreted languages are slower than compiled languages.

## Just In Time Compilation
JavaScript uses a mix of compilation and interpretation. Entire code is compiled to machine code and executes it right away but no portable file will be executed because execution happens right after compilation. When JS code goes in to eh JS engine, code is parsed to an abstract syntax tree (AST) by splitting each line of code into pieces that are meaningful to the language like const or function keywords and then saving them into the tree in a structured way. Syntax errors are also checked. The tree will be used to create the machine code. Compilation then happens after taking the tree and converts it into machien code then execution happens. Code is optimized and recompiled while executing. New optimized code replaces the old code without stopping execution. This happens in special threads in the JS engine that can't be accessed with our code. It is separate from the main thread.

## Parse
Read a line of code or a content of a file or data.

## JavaScript Runtime
JavaScript runtime got a common example which is the browser. A JS runtime is like a big container that got all the things we need to use JS in the browser. JS engine is the heart of any JS runtime. JS runtime also need the JS engine and access to web APIs (DOM, timers, fetch API, console.log, etc.) to work properly. Web APIs are functionalities provided to the JS engine but not part of JS language. JS gets access to these APIs through the global window object. Web APIs are part of the JS runtime. A JS runtime also got a callback queue (click, timer, data, etc.).

## Callback Functions
We attach event handler functions to DOM elements. The event handler functions are callback functions.

## Callback Queue
A callback queue is a data structure with all the callback functions that are ready to be executed. When the event happens, the callback function will be called. The callback function will be in the callback queue, when the call stack is empty, the callback function will be in the stack to be executed. This happens because of event loop.

## Event Loop
Event loop takes callback functions from the callback queue and places them in the call stack to be executed.

## Node JS JavaScript Runtime
In a node JS JavaScript runtime, there are now web APIs but instead we have multiple C++ bindings and a thread pool.

## JavaScript Code Execution
After compilation, a global execution context will be created for top level code. Top level code is code that are not inside any functions. Code outside of functions will be executed. After execution of top level code, functions will be executed next. Each function call got its own execution context with information needed to execution the function and the same will go for methods. After execution of functions, the JS engine will wait for callback functions to execute them.

## Global Execution Context
There is only one global execution context in a JS project. It is a default context.

## Execution Context
Environment in which a piece of JS code is executed. Contains information for local variables, arguments, etc. An execution context got a variable environment, scope chain and `this` keyword.

## Variable Environment
Variable environment is inside of an execution context. It is where all variables, function declarations and a special `arguments` object is also stored. This object contains all arguments passed to the function that the execution context belongs to. Score chain is also stored. The special `this` keyword is also stored in the variable environment. Content of variable environment is generated in creation phase before execution. Execution contexts for arrow functions don't have `arguments` object and `this` keyword. Arrow functions can use `arguments` object and `this` keyword from their closest regular function parent.

## Scope Chain
The scope chain got references to variables that are located outside of the current function. The scope chain is stored in each execution context.

## Scoping
Scoping is how variables are organized and accessed. It is where variables live.

## Lexical Scoping
JS got lexical scoping. Lexical scoping means that the way variables are organized and accessed is entirely controlled by the placement of functions and of blocks in code. A function written inside another function can access the variables in the parent function.

## Scope
Scope is the space or environment where a variable is declared (variable environment for the variables of functions). There are global scope, function scope and block scope.

## Scope Of A Variable
Region where a variable can be accessed.

## Global Scope
For top level scope. Variables outside of any functions or block. Can be accessed anywhere.

## Function Scope
Functions create scope. Variables declared inside the function scope are only accessible inside the function. This is local scope.

## Block Scope
Variables are only accessible inside the block. This will happen to `let` and `const` variables but not `var`. Functions are blocked scope when in `strict` mode.

## Variable Lookup
Current scope will be prioritized when looking for a variable and use that and if it doesn't exist, only then will variable lookup will happen to find it in parent scope. If a variable is not in the current scope, scope chain will be traversed and a search will happen in the parent scope to find that variable. A variable can be accessed as long as it is from parent scope and the same happens to arguments and functions. 

## Hoisting
Code is scanned for variable declarations and a new property is created in the variable environment object. Hoisting makes it possible to use variables before they are declared.

Hoisted:
- Function Declarations [Value is actual function]
- `var` variables [Value is `undefined`]

Not Hoisted:
- `let` and `const` variables (technically hoisted but not in practice) [Value is `uninitialized`, TDZ]

Arbitrary:
- Function Expressions and Arrow Functions (depends if using var or let / const)

## Temporal Dead Zone
A region before the variable declaration. TDZ is added to avoid errors. Hoisting exists to implement other programming techniques like mutual recursion.

## Window Object
A global object of JS in the browser. Variables declared with `let` and `const` don't create properties in `window` unlike `var`. `window` got `alert` and other things in it.
```jsx
var x = 58;
console.log(window.x);
```

## This Keyword
`this` is a special variable that is created for every execution context (every function). `this` points to the owner of the function where `this` is used. `this` can also be thought of pointing to the caller or the one who called the function. `this` is not static (not a fixed value). The value will depend on how the function is called and the value is assigned when the function is called. In a method, `this` points to the object calling the method. `this` is undefined in a normal function call (when not in `strict`, `this` is `window`). Arrow functions don't have `this` so `this` will point to the surrounding function (lexical `this`). In an event listener, `this` will point to the DOM element where the event listener is attached to. `this` don't point to the function itself or variable environment. Calling a function can be done with `new`, `call`, `apply` and `bind`. In `strict`, `this` will be undefined in a function expression but without `strict`, it will be the global object `window`. `this` will be `window` when used in an arrow function because there is no `this` for arrow functions. A function expression got its own `this`.

`this` points to `window` when used outside of functions or in top level code.
```jsx
console.log(this);
```

Accessing a property that doesn't exist will give undefined.

`this` will point to `window` because arrow functions don't have `this` and creating the object isn't a new scope. Don't use arrow functions as methods.
```jsx
const jonas = {
    firstName: "Jonas",
    greet: () => console.log(`${this.firstName}`);
}

jonas.greet();
```

`this` can create problems. When a function is created inside a method, `this` will become `undefined` because a normal function call is used.
```jsx
const jonas = {
    firstName: "Jonas",

    calcAge: function () {
        const isMillenial = function () {
            console.log(this.year);
        }

        isMillenial();
    }
}
```

Create and use `self` (also called `that`) to solve the problem to remember `this`.
```jsx
const jonas = {
    firstName: "Jonas",

    calcAge: function () {

        const self = this;
        const isMillenial = function () {
            console.log(self.year);
        }

        isMillenial();
    }
}
```

Use an arrow function instead since arrow functions don't have `this` as an alternative solution.
```jsx
const jonas = {
    firstName: "Jonas",

    calcAge: function () {

        const isMillenial = () => {
            console.log(this.year);
        }

        isMillenial();
    }
};
```

## Arguments Keyword
`arguments` is only available in regular functions. Functions also get access to `arguments` keyword and not just `this` keyword. `arguments` is useful when need a function to accept more parameters than we specified. `arguments` is not that important because there is a modern way of dealing with multiple parameters.

Show `arguments`.
```jsx
const addExpression = function (a, b) {
    console.log(arguments);

    return a + b;
};

addExpression(2, 5);
```

We can put more arguments than parameters set in the function. They won't have names but they will be added to `arguments`. An array can be used to loop over the additional values.
```jsx
const addExpression = function (a, b) {
    console.log(arguments);

    return a + b;
};

addExpression(2, 5, 8, 12);
```

Arrow functions don't have `arguments`.

## Method Borrowing
An object borrows or copies the method of another object to avoid duplicate.
```jsx
const jonas = {
    year: 1991,
    calcAge: function () {
        console.log(2037 - this.year);
    }
};

const matilda = {
    year: 2017
};

matilda.calcAge = jonas.calcAge
```

## Memory Management
Primitives are stored in the variable environment of execution context in the call stack while objects (object literals, arrays, functions, etc.) will be stored in the heap. The variable environment will only contain object references to the objects that are in the heap.

Copy the object reference. `location` and `newLocation` will both point to the same object in the heap. `location` will reflect new changes.
```jsx
const location = {
    city: "Faro"
};

const newLocation = location;
newLocation.city = "Lisbon";
console.log(location);
```

Objects are not copied when they are passed into a function. Only the reference that points to the object is passed to the function.

## Create A New Copy Of An Object
Use the spread operator `...` to create a new object in the heap. We are creating a new object since we are using `{}` in `{...jessica}`. The spread operator will copy all properties of the object.

`jessicaCopy` will have the reference that points to a new object. The original won't have its property changed.

This is only a shallow copy.
```jsx
const jessica = {
    lastName: "Williams"
};

const jessicaCopy = {...jessica};
jessicaCopy.lastName = "Davis";
console.log(jessica, jessicaCopy);
```

## Shallow Copy Of An Object
A shallow copy means only the primitive values are copied from the object from the first level. Reference to an object inside the original object will also be copied.

`jessicaCopy` is a shallow copy because adding `"Mary"` will also change the original `jessica` because `family` is an object reference that points to an object in the heap. That object reference is also copied and `jessicaCopy` also got that reference to the object.
```jsx
const jessica = {
    lastName: "Williams",
    family: ["Alice", "Bob"]
};

const jessicaCopy = {...jessica};
jessicaCopy.lastName = "Davis";
jessicaCopy.family.push = "Mary";
console.log(jessica, jessicaCopy);
```

## Deep Copy (Deep Clone) Of An Object
A copy of the entire object, including all nested objects. Usually what we need.

Use `structuredClone()` to create a deep copy. It is a function that is available to all modern browsers. It will not work in older browsers. Argument is an object we want to clone. `lodash` is an external library that was used before `structuredClone()`.
```jsx
const jessica = {
    lastName: "Williams",
    family: ["Alice", "Bob"]
};

const jessicaClone = structuredClone(jessica);
jessicaClone.family.push = "Mary";
console.log(jessica, jessicaClone);
```

## Garbage Collection
Variable environment is deleted when the execution context is popped off from the stack. The memory they occupied is released for future usage. Variables in global execution context never disappears. Garbage collection uses mark and sweep algorithm. All objects that are reacheable from a root will be marked as alive. Roots are global execution context, execution context, closure, event listener, active timer, etc. Roots are starting points. Objects can be reached by traversing the references that points to those objects. Some objects may have references that points to other objects. Those will be marked as alive. When the execution context is popped off, the objects they point to will be marked as not alive and they will be removed in the sweep phase. Event listeners and active timers should all be deactivated when not needed anymore. Avoid declaring large objects as global objects.

## Memory Leak
Memory leak happens when an object is not needed by the application and is still incorrectly reachable or when objects are not removed in the heap because event listeners or active timers are not deactivated and they will still use memory even if they are not needed anymore. Same with big objects as global objects.

## Destructuring
A way of unpacking values from an array or object into separate variables. It is used to break a complex data structure down into a smaller data structure.

## Array Destructuring
The original array won't be changed. Use destructuring to retrieve elements from the array and store them into variables in an easy way. Use `[]` for array destructuring to create variables.

Declare three variables. We are not creating an array. We are just using the destructuring assignment.
```jsx
const numbersArray = [2, 3, 4];

const [x, y, z] = numbersArray;
```

We can get a part of the array only.
```jsx
const numbersArray = [2, 3, 4];

const [first, second] = numbersArray;
```

We can skip the middile value by using a hole.
```jsx
const numbersArray = [2, 3, 4];

const [a, ,b] = numbersArray;
```

We can swap values.
```jsx
const numbersArray = [2, 3, 4];

let [main, secondary] = numbersArray;

[main, secondary] = [secondary, main];
```

We can receive multiple values from a function with destructuring.

Create three variables.
```jsx
const getNumbers = function () {
    return [10, 11, 12];
};

const [a, b, c] = getNumbers();
```

Nested destructuring.

Skip `4` and store the other values in a variable.
```jsx
const nested = [2, 4, [5, 6]];

const [a, , [b, c]] = nested;
```

If we read an array element that doesn't exist, we get `undefined` so we can use default values.
```jsx
const unknownArray = [8, 9];

const [a = 1, b = 1, c = 1] = unknownArray;
```

## Object Destructuring
We use `{}` for object destructuring because `{}` is also used for creating objects. We need to use the exact property names of the variables we want to get. Order is not important in objects so we don't need to skip. We just put the name of properties.

Create three new variables.

```jsx
const restaurant = {
  name: "Classico Italiano",
  location: "Italy",
};

const {name, location} = restaurant;
```

Use `:` to create new names for the new variables. This is helpful when using APIs or third party data.
```jsx
const restaurant = {
  name: "Classico Italiano",
  location: "Italy",
};

const {name: restaurantName, location: restaurantLocation} = restaurant;
```

We can put default values when the property doesn't exist. `menu` property won't have a new variable name if the property exists. `starters` will be the new variable name.
```jsx
const restaurant = {
  name: "Classico Italiano",
  location: "Italy",
};

const {menu = [], starterMenu: starters = []} = restaurant;
```

We need to use `()` because without them, JS expects a code block when there is `{}`. We can't use `let {a, b} = obj;` or `const {a, b} = obj;` because `a` and `b` are already declared.
```jsx
let a = 111;
let b = 999;
const obj = {a: 23, b: 7, c: 14};

({a, b} = obj);
```

In nested objects, further destructure the object with `:`, `{}` and exact property name.
```jsx
const restaurant = {
  openingHours: {
    fri: {
      open: 11,
      close: 23,
    },
  },
};

const {name, openingHours, categories} = restaurant;
const {fri: {open, close}} = openingHours;
```

Use new variable names with destructuring nested objects.
```jsx
const restaurant = {
  openingHours: {
    fri: {
      open: 11,
      close: 23,
    },
  },
};

const {name, openingHours, categories} = restaurant;
const {fri: {open: openingTime, close: closingTime}} = openingHours;
```

We pass an object in the function call and then use object destructuring right away creating four variables instead of the function receiving one object variable. This can be used if we don't want to follow the order of arguments to do a function call.
```jsx
const restaurant = {
  name: 'Classico Italiano',
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],

  orderDelivery: function({starterIndex, mainIndex, time, address}) {
    console.log(this.starterMenu[starterIndex], this.mainMenu[mainIndex], time, address);
  }
};

restaurant.orderDelivery({
    time: "22:30",
    address: "Via del Sole, 21",
    mainIndex: 2,
    starterIndex: 2,
});
```

Using destructuring right away can be added with default values.
```jsx
const restaurant = {
  name: 'Classico Italiano',
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],

  orderDelivery: function({starterIndex = 1, mainIndex = 0, time = "20:00", address}) {
    console.log(this.starterMenu[starterIndex], this.mainMenu[mainIndex], time, address);
  }
};

restaurant.orderDelivery({
    address: "Via del Sole, 21",
    starterIndex: 1,
});
```

## Iterables
Things like arrays, strings, maps or sets but not objects.

## Spread Operator
`...` also works on objects. `...` only works on building an array or passing arguments to a function. `...` works on iterables. Use `...` to unpack or expand an array to its individual elements. We can use `...` instead of looping in the array. `...` doesn't create new variables and it takes all elements in the array so we can only use it in places that got values separated by `,`.

`...arr` will be replaced by its individual values.

Build an array.
```jsx
const arr = [7, 8, 9];
const newArray = [1, 2, ...arr];
```

`...` can be used while passing an array to a function to pass the values individually so to pass multiple elements. We can use `...` when we want to write an array.
```jsx
const arr = [7, 8, 9];
console.log(...arr);
```

A new array will be created because of `[]`. We are not changing `mainMenu`.
```jsx
const restaurant = {
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],
};

const newMenu = [...restaurant.mainMenu, "Gnocci"];
```

Use `...` to create shallow copies of arrays. Similar to `Object.assign`.
```jsx
const restaurant = {
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],
};

const newMenuCopy = [...restaurant.mainMenu];
```

Join two arrays.
```jsx
const restaurant = {
    starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
    mainMenu: ['Pizza', 'Pasta', 'Risotto'],
};

const menu = [...restaurant.mainMenu, ...restaurant.starterMenu];
```

Using `...` on a string. `...` can't be use in a template literal.
```jsx
const str = "Jonas";
const letters = [...str, " ", "S."];
```

```jsx
const restaurant = {
  orderPasta: function (ingredient1, ingredient2, ingredient3) {
    console.log(ingredient1, ingredient2, ingredient3);
  },
};

const ingredients = [prompt("Ing1"), prompt("Ing2"), prompt("Ing3")];
restaurant.orderPasta(...ingredients);
```

Create an object with `...`. Adding new properties is ok.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};

const newRestaurant = {foundedIn: 1998, ...restaurant, founder: "Guiseppe"};
```

Creating a copy of an object. The `name` of the original object is different from that of the copy.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};

const restaurantCopy = {...restaurant};
restaurantCopy.name = "Ristorante Roma";
```

## Array Literal
Array literal is a way to create arrays.
```jsx
const myArray = [];
```

## Rest Pattern
Spread is used in values with commands, rest is used in variable names separated by commas. Rest can do the opposite of spread. Rest is used to pack multiple elements into an array. There can only be one rest in a destructuring assignment. Rest also works on objects. Remaining elements will be in a new object.

Create new array with rest. The remaining elements will be in the array. Destructuring is used.
```jsx
const arr = [1, 2, 3, 4, 5];
const [a, b, ...others] = arr;
```

Rest must always be the last in the destructuring assignment. Skipped elements won't be in the array created with rest.
```jsx
const restaurant = {
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],
};
const [pizza, , risotto, ...otherFoods] = [...restaurant.mainMenu, ...restaurant.starterMenu];
```

Get `sat` and put the other days in a new object. Rest also works on objects. Use the exact property name.
```jsx
const restaurant = {
  openingHours: {
    thu: {
      open: 12,
      close: 22,
    },
    fri: {
      open: 11,
      close: 23,
    },
    sat: {
      open: 0, // Open 24 hours
      close: 24,
    },
  },
};

const {sat, ...weekdays} = restaurant.openingHours;
```

Use rest parameters for any number of arguments. We don't specify the number of arguments. We take all arguments and create an array.
```jsx
const add = function (...numbers) {
    console.log(numbers);
};

add(2, 3);
add(5, 3, 7, 2);
```

We can use spread operator so that we have a function that can take individual values and arrays instead of a function that only takes arrays.

Use spread to convert the array into separate values.
```jsx
const add = function (...numbers) {
    console.log(numbers);
};

const x = [23, 5, 7];
add(...x);
```

It is ok to only put one argument. The array will be empty.
```jsx
const restaurant = {
  orderPizza: function (mainIngredient, ...otherIngredients) {
    console.log(mainIngredient);
    console.log(otherIngredients);
  },
};

restaurant.orderPizza("mushrooms", "onion", "olives", "spinach");
restaurant.orderPizza("mushrooms");
```

## Short Ciruiting
Short circuiting is when OR stops evaluation when evaluating a truthy value or when AND stops evaluation when evaluating a falsy value. Logical operators can use any data types, return any data types and do short circuiting or short circuit evaluation.

OR operator will return `3`.
```jsx
console.log(3 || "Jonas");
```

In OR operator, if the first value is a truthy value, it will immediately return that first value. The other operand won't be evaluated.

Output will be `Jonas`, `true`, `null` and `"Hello"`.
```jsx
console.log("" || "Jonas");
console.log(true || 0);
console.log(undefined || null);
console.log(undefined || 0 || "" || "Hello" || 23 || null);
```

We can set the value of a variable if another variable exists. If it doesn't exists, use a default value. A variable doesn't exist so it is `undefined`.

Value will be `10`. Will not work if `restaurant.numGuests` is zero.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};

const guests1 = restaurant.numGuests ? restaurant.numGuests : 10;
```

Value will be `23`. Will not work if `restaurant.numGuests` is zero.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};
restaurant.numGuests = 23;
const guests1 = restaurant.numGuests ? restaurant.numGuests : 10;
```

We can use OR operator to set variables. Value is `10`. Will not work if `restaurant.numGuests` is zero.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};
const guest2 = restaurant.numGuests || 10;
```

Value is `23`. Will not work if `restaurant.numGuests` is zero.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};
restaurant.numGuests = 23;
const guest2 = restaurant.numGuests || 10;
```

AND operator works the opposite way. AND short circuits when the first value is falsy and returns that falsy value and the next operand is not evaluated.

Value is `0`.
```jsx
console.log(0 && "Jonas");
```

Value is `Jonas`.
```jsx
console.log(7 && "Jonas");
```

Value is `null`.
```jsx
console.log("Hello" && 23 && null && "jonas");
```

Check if the function exists then execute it if it exists.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};

if (restaurant.orderPizza) {
    restaurant.orderPizza("mushrooms", "spinach");
}
```

We can use AND. If function doesn't exist, it will be undefined and evaluation stops. If it exists, we call the function. We can use `&&` to check if a value is truthy value and for a function call.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};

restaurant.orderPizza && restaurant.orderPizza("mushrooms", "spinach");
```

## Nullish Coalescing Operator
It works almost the same as OR operator. Nullish coalescing operator works with the idea of nullish values instead of falsy values. Nullish values are `null` and `undefined`. It does not include zero or empty string.

Value is `0`.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};
restaurant.numGuests = 0;
const guestCorrect = restaurant.numGuests ?? 10;
```

Value is `10`.
```jsx
const restaurant = {
  name: 'Classico Italiano',
};

const guestCorrect = restaurant.numGuests ?? 10;
```

## Logical OR Assignment
Similar to OR operator short circuiting. If left operand is falsy, assign a value or if variable exists, use its value. If variable doesn't exists, use a default value. Doesn't work when value is zero.

Use OR opeator. We want to set a default number of guests for all restaurant objects that don't have that property. Pretend restaurant objects are data from some API.

Return `numGuests` if it exists (not falsy), otherwise return `10`.

`rest2.numGuests` will be `10` because it doesn't have `numGuests` or that its first operand returned `undefined`. `rest1.numGuests` is non zero so it is returned as is.
```jsx
const rest1 = {
  name: "Capri",
  numGuests: 20
};

const rest2 = {
  name: "La Piazza",
  owner: "Giovanni Rossi"
};

rest1.numGuests = rest1.numGuests || 10;
rest2.numGuests = rest2.numGuests || 10;

console.log(rest1);
console.log(rest2);
```

Same as above. `||=` assigns a value to a variable if that variable is falsy. This won't work if variable is zero or empty string.
```jsx
const restaurant1 = {
    name: "Capri",
    numGuests: 20,
};
const restaurant2 = {
    name: "La Piazza",
    owner: "Giovanni Rossi",
};
restaurant1.numGuests ||= 10;
restaurant2.numGuests ||= 10;
```

## Logical AND Assignment
Almost similar to AND operator short circuiting. If variable is truthy, assign a value when using `&&=`.

We want to anonymize the names. If there is owner, replace the string. Stop evaluation when first value is falsy.

If first value is truthy, evaluate the second operand and return its value.
`rest1.owner` doesn't exist or `undefined` and since it is falsy, it will be returned as is.
`rest2.owner` will become `<ANONYMOUS>` because `owner` exists so second operand is evaluated and returned.
```jsx
const rest1 = {
  name: "Capri",
  numGuests: 20
};

const rest2 = {
  name: "La Piazza",
  owner: "Giovanni Rossi"
};

rest1.owner = rest1.owner && "<ANONYMOUS>";
rest2.owner = rest2.owner && "<ANONYMOUS>";
console.log(rest1);
console.log(rest2);
```

`&&=` is different from short circuiting of `&&`.

`restaurant1.owner` will not show in the output and won't have `undefined`. `restaurant2.owner` will become `<ANONYMOUS>`.

We can use `&&=` to assign a value that is already defined.

`&&=` will assign a value to a variable if it is truthy.
```jsx
const restaurant1 = {
    name: "Capri",
    numGuests: 0,
};
const restaurant2 = {
    name: "La Piazza",
    owner: "Giovanni Rossi",
};
restaurant1.owner &&= "<ANONYMOUS>";
restaurant2.owner &&= "<ANONYMOUS>";
```

## Logical Nullish Assignment Operator
If variable is nullish (`null` or `undefined`), assign a value. Zero and empty string is not nullish value.

If variable exists, use its value even if it is zero. If variable doesn't exist, use a default value.

`restaurant1.numGuests` is `0`. `restaurant2.numGuests` will become `10` because it is `undefined`.
```jsx
const restaurant1 = {
    name: "Capri",
    numGuests: 0,
};
const restaurant2 = {
    name: "La Piazza",
    owner: "Giovanni Rossi",
};
restaurant1.numGuests ??= 10;
restaurant2.numGuests ??= 10;
```

## For Of Loop
Similar to for loop but there is no need for a counter variable and incrementing it. Loop will repeat depending on the number of items in the array. It is needed to specify the element variable which can be any name. `continue` and `break` can be used.
```jsx
const restaurant = {
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],
};

const allMenu = [...restaurant.starterMenu, ...restaurant.mainMenu];

for (const item of allMenu) {
    console.log(item);
}
```

We can get the index with `entries()`. `entries()` will make the output be an array with the index and element. `menu.entries()` is an array iterator.
```jsx
const restaurant = {
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],
};

const allMenu = [...restaurant.starterMenu, ...restaurant.mainMenu];

for (const item of allMenu.entries()) {
    console.log(item);
}
```

We can use `[0]` to get the index and `[1]` to get the element.
```jsx
const restaurant = {
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],
};

const allMenu = [...restaurant.starterMenu, ...restaurant.mainMenu];

for (const item of allMenu.entries()) {
    console.log(`Item #${item[0]}: ${item[1]}`);
}
```

Destructuring can be used.
```jsx
const restaurant = {
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],
};

const allMenu = [...restaurant.starterMenu, ...restaurant.mainMenu];

for (const [index, element] of allMenu.entries()) {
    console.log(`Item #${index}: ${element}`);
}
```

## Enhanced Object Literal
We need to write the variable name when we want to add an object inside another object.
```jsx
const restaurant = {
    openingHours: openingHours,
};

const openingHours = {
    thu: {
        open: 12,
        close: 22,
    },
};
```

It is shorter with enhanced object literal. The name of the variable and the name of the property should match.
```jsx
const restaurant = {
    openingHours,
};

const openingHours = {
    thu: {
        open: 12,
        close: 22,
    },
};
```

We need the `function` keyword before when creating functions.
```jsx
const restaurant = {
    order: function () {
        console.log("Hello");
    },
};
```

Creating functions is shorter. `function` keyword is not needed for functions.
```jsx
const restaurant = {
    order() {
        console.log("Hello");
    },
};
```

We can use `12 + 12` in the values.
```jsx
const openingHours = {
    thu: {
        open: 12,
        close: 22,
    },
    fri: {
        open: 11,
        close: 23,
    },
    sat: {
        open: 0,
        close: 12 + 12,
    },
};
```

Computations can now be done in the property name with `[]`.
```jsx
const weekdays = ["mon", "tue", "wed", "thu", "fri", "sat", "sun"];
const openingHours = {
    [weekdays[3]]: {
        open: 12,
        close: 22,
    },
    [weekdays[4]]: {
        open: 11,
        close: 23,
    },
    [`day-${2+4}`]: {
        open: 0,
        close: 12 + 12,
    },
};
```

## Optional Chaining
We use `?.` to check if a variable exists. We can use it on methods and arrays.

`restaurant.openingHours.mon` property doesn't exist so it is `undefined`. Let's pretend that we don't know if this restaurant opens on monday or not and data came from an API.

We want to know the opening hour on monday. `restaurant.openingHours.mon.open` will give us an error because we are looking for a property that is inside `undefined`.

We use `?.` to check if something optional exists.

With `?.`, if a property doesn't exist, `undefined` is returned immediately.

If `mon` exists, read `open` property. If `mon` doesn't exist, return `undefined` immediately. Zero and empty string are considered truthy values.
```jsx
const restaurant = {
  openingHours: {
    thu: {
      open: 12,
      close: 22,
    },
    fri: {
      open: 11,
      close: 23,
    },
    sat: {
      open: 0, // Open 24 hours
      close: 24,
    },
  },
};

console.log(restaurant.openingHours.mon?.open);
```

If statement removes the error but it will be hard to use it if we have many variables to check if they exist. So if we check friday too.
```jsx
if (restaurant.openingHours.mon) {
    console.log(restaurant.openingHours.mon.open);    
}
```

`?.` can be used multiple times to check if multiple optional properties exist.
```jsx
const restaurant = {
  openingHours: {
    thu: {
      open: 12,
      close: 22,
    },
    fri: {
      open: 11,
      close: 23,
    },
    sat: {
      open: 0, // Open 24 hours
      close: 24,
    },
  },
};

console.log(restaurant.openingHours?.mon?.open);
```

There is no property with the name `day` so `restaurant.openingHours.day` won't work so we use `[]`. If value is `undefined` we print a different string. We need to use `??` because `||` will consider zero as the variable not existing.
```jsx
const restaurant = {
  openingHours: {
    thu: {
      open: 12,
      close: 22,
    },
    fri: {
      open: 11,
      close: 23,
    },
    sat: {
      open: 0, // Open 24 hours
      close: 24,
    },
  },
};

const days = ["mon", "tue", "wed", "thu", "fri", "sat", "sun"];

for (const day of days) {
    const open = restaurant.openingHours[day]?.open;
    console.log(`On ${day}, we open at ${open}` || "closed");
}
```

Check if method exists else print a string.
```jsx
const restaurant = {
  name: 'Classico Italiano',
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],

  order: function(starterIndex, mainIndex) {
    return [this.starterMenu[starterIndex], this.mainMenu[mainIndex]];
  },
};
console.log(restaurant.orderRisotto?.(0, 1) ?? "Method does not exist");
```

Optional chaining in arrays. Check if first element exists. If it exists, get property else print a string.
```jsx
const usersArray = [
    {
        name: "Jonas",
        email: "hello@jonas.io",
    }
];

console.log(users[0]?.name ?? "User array is empty");
```

## Loop Over An Object
We can loop over an object in an indirect way. Object is not an iterable.

using `Object.keys` will return an array where the elements are the properties and we can use this to know how many properties are in the object.
```jsx
const restaurant = {
  name: 'Classico Italiano',
  openingHours: {
    thu: {
      open: 12,
      close: 22,
    },
    fri: {
      open: 11,
      close: 23,
    },
    sat: {
      open: 0, // Open 24 hours
      close: 24,
    },
  },
};

const {name, openingHours} = restaurant;

for (const day of Object.keys(openingHours)) {
  console.log(day);
}
```

If we want the object's values, we use `Object.values()`. Only values will be printed.
```jsx
const restaurant = {
  name: 'Classico Italiano',
  openingHours: {
    thu: {
      open: 12,
      close: 22,
    },
    fri: {
      open: 11,
      close: 23,
    },
    sat: {
      open: 0, // Open 24 hours
      close: 24,
    },
  },
};

const {name, openingHours} = restaurant;

const values = Object.values(openingHours);
console.log(values);
```

To loop in the entire object, we need `Object.entries()` which will return an array of arrays. It will return keys and values. In arrays, `entries()` returned the index and the element.
```jsx
const restaurant = {
  name: 'Classico Italiano',
  openingHours: {
    thu: {
      open: 12,
      close: 22,
    },
    fri: {
      open: 11,
      close: 23,
    },
    sat: {
      open: 0, // Open 24 hours
      close: 24,
    },
  },
};

const {name, openingHours} = restaurant;

const entries = Object.entries(openingHours);

for (const [key, {open, close}] of entries) {
  console.log(key, open, close);
}
```

## Sets
A set is a collection of unique values. It is an iterable and is like an array. Order is irrelevant. There is no method to get an item in a set so use arrays to get data that will be stored first. We use sets to remove duplicates in arrays. Sets can't replace arrays. If you need to store values in order or might contain duplicates or manipulate data, use arrays. Arrays are more important.

We need to pass an iterable like an array.

We need to use a constructor when creating sets. Only three strings will be in the set. Duplicates are removed. Sets can have mixed data types and not just strings.
```jsx
const foods = [
  "Pasta",
  "Pizza",
  "Pizza",
  "Risotto",
  "Pasta",
  "Pizza",
];

const ordersSet = new Set(foods);
console.log(ordersSet);
```

Strings are also iterables so it can be turned into a set.
```jsx
console.log(new Set("Jonas"));
```

Set can be empty.
```jsx
console.log(new Set());
```

Get the `size` of the set.
```jsx
const foods = [
  "Pasta",
  "Pizza",
  "Pizza",
  "Risotto",
  "Pasta",
  "Pizza",
];

const ordersSet = new Set(foods);
console.log(ordersSet.size);
```

Check if an item is in the set with `has()`.
```jsx
const foods = [
  "Pasta",
  "Pizza",
  "Pizza",
  "Risotto",
  "Pasta",
  "Pizza",
];

const ordersSet = new Set(foods);
console.log(ordersSet.has("Pizza"));
```

Nothing will happen if the same item is added many times to the set with `add()`. Only one will be added.
```jsx
const foods = [
  "Pasta",
  "Pizza",
  "Pizza",
  "Risotto",
  "Pasta",
  "Pizza",
];

const ordersSet = new Set(foods);
ordersSet.add("Garlic Bread");
ordersSet.add("Garlic Bread");
```

Remove item with `delete()`.
```jsx
const foods = [
  "Pasta",
  "Pizza",
  "Pizza",
  "Risotto",
  "Pasta",
  "Pizza",
];

const ordersSet = new Set(foods);
ordersSet.delete("Risotto");
```

Remove all items in the set with `clear()`.
```jsx
const foods = [
  "Pasta",
  "Pizza",
  "Pizza",
  "Risotto",
  "Pasta",
  "Pizza",
];

const ordersSet = new Set(foods);
ordersSet.clear();
```

We can loop over sets.
```jsx
const foods = [
  "Pasta",
  "Pizza",
  "Pizza",
  "Risotto",
  "Pasta",
  "Pizza",
];

const ordersSet = new Set(foods);

for (const order of ordersSet)
  console.log(order);
```

We can convert sets into arrays easily with spread.
```jsx
const foods = [
  "Pasta",
  "Pizza",
  "Pizza",
  "Risotto",
  "Pasta",
  "Pizza",
];

const ordersSet = [...new Set(foods)];
```

Use `intersection()` to find what are the common items in the two sets. Returns a new set. Only works on modern browsers.
```jsx
const italianFoods = new Set([
  "pasta",
  "gnocchi",
  "tomatoes",
  "olive oil",
  "garlic",
  "basil",
]);

const mexicanFoods = new Set([
  "tortillas",
  "beans",
  "rice",
  "tomatoes",
  "avocado",
  "garlic",
]);

const commonFoods = italianFoods.intersection(mexicanFoods);
console.log(commonFoods);
```

`union()` will get all elements in the two sets. Only unique values will be in the set.
```jsx
const italianFoods = new Set([
  "pasta",
  "gnocchi",
  "tomatoes",
  "olive oil",
  "garlic",
  "basil",
]);

const mexicanFoods = new Set([
  "tortillas",
  "beans",
  "rice",
  "tomatoes",
  "avocado",
  "garlic",
]);

const italianMexicanFusion = italianFoods.union(mexicanFoods);
console.log(italianMexicanFusion);
```

`difference()` will give a new set that got all elements present in the first set but not present in the second set (A - B). We get elements that are unique in the first set. Order of set matters.
```jsx
const italianFoods = new Set([
  "pasta",
  "gnocchi",
  "tomatoes",
  "olive oil",
  "garlic",
  "basil",
]);

const mexicanFoods = new Set([
  "tortillas",
  "beans",
  "rice",
  "tomatoes",
  "avocado",
  "garlic",
]);

const uniqueItalianFoods = italianFoods.difference(mexicanFoods);
console.log(uniqueItalianFoods);
```

Symmetric difference will give us all elements present in either sets but not present in both. We will get unique elements in first set and unique elements in second set but not the common elements.
```jsx
const italianFoods = new Set([
  "pasta",
  "gnocchi",
  "tomatoes",
  "olive oil",
  "garlic",
  "basil",
]);

const mexicanFoods = new Set([
  "tortillas",
  "beans",
  "rice",
  "tomatoes",
  "avocado",
  "garlic",
]);

const uniqueItalianAndMexicanFoods = italianFoods.symmetricDifference(mexicanFoods);
console.log(uniqueItalianAndMexicanFoods);
```

Check if there are no common elements in the two sets.
```jsx
const italianFoods = new Set([
  "pasta",
  "gnocchi",
  "tomatoes",
  "olive oil",
  "garlic",
  "basil",
]);

const mexicanFoods = new Set([
  "tortillas",
  "beans",
  "rice",
  "tomatoes",
  "avocado",
  "garlic",
]);

console.log(italianFoods.isDisjointFrom(mexicanFoods));
```

Other methods are `isSubsetOf()` and `isSuperSetOf()`.

## Maps
Maps are more useful than sets. Map is a data structure that we can use to map values to keys. It is like an object where data is stored in key value pairs. In maps, the keys can have any type. Objects can only have strings as keys. Keys in maps can be objects, arrays, or maps. Maps are iterables. Keys should be unique and values can be duplicates.

We can create an empty map.
```jsx
const rest = new Map();
```

We can use `set` to add an item to the map. First argument is the name of the key and then second argument is the value.

Key can be any type. Let's say the restaurant have two locations.

`set()` will update and also returns the updated map.

We can chain `set()` since it will return the updated map. `get()` will read data from the map.

`get()` will need the kay with the correct data type as an argument. We can use boolean values as keys but code might become unreadable to use those keys.

`has()` will check if the map contains the key. Returns a boolean value. Argument is key.

`delete()` needs the key as argument to delete the element in the map.

Maps got the `size` property.

We can also remove all elements from the map.

We can also delete properties in objects using the delete operator. It is a slow process so it is not encouraged.

We can use arrays or objects as keys.

We can also set DOM elements as keys.
```jsx
const rest = new Map();
rest.set("name", "Classico Italiano");
rest. set(1, "Firenze, Italy");
rest. set(2, "Lisbon, Portugal");
rest
  .set("categories", ["Italian", "Pizzeria", "Vegetarian", "Organic"],)
  .set("open", 11)
  .set("close", 23)
  .set(true, "We are open")
  set(false, "We are closed");
console.log(rest.get("name"));
console.log(rest.get(true));
const time = 16;
console.log(rest.get(time > rest.get("open") && time < rest.get("close")));
console.log(rest.has("categories"));
rest.delete(2);
console.log(rest.size);
rest.clear();
const arr = [1, 2]
rest.set(arr, "Test");
console.log(rest.get(arr));
rest.set(document.querySelector("h1"), "Heading");
```

After using an array as a key, we can't use the same value and expect it to work.

The object `[1, 2]` in `get()` is not the same object `[1, 2]` in `set()` when stored in the heap so an error will happen.
```jsx
rest.set([1, 2], "Test");
console.log(rest.get([1, 2]));
```

Use a variable instead.
```jsx
const arr = [1, 2]
rest.set(arr, "Test");
console.log(rest.get(arr));
```

Another way of populating the map without using `set()`. We need to pass an argument that is an array with arrays inside it. The first item is the key in the array while the second item is the value.
```jsx
const question = new Map([
  ["question", "What is the best programming language in the world?"],
  [1, "C"],
  [2, "Java"],
  [3, "JavaScript"],
  ["correct", 3],
  [true, "Correct"],
  [false, "Try again!"],
]);

console.log(question);
```

`Object.entries()` returns an array of arrays where the first item is the key and the second item is the value. It means we can convert an object to maps.
```jsx
const restaurant = {
  openingHours: {
    thu: {
      open: 12,
      close: 22,
    },
    fri: {
      open: 11,
      close: 23,
    },
    sat: {
      open: 0, // Open 24 hours
      close: 24,
    },
  },
};
const {openingHours} = restaurant;
const hoursMap = new Map(Object.entries(openingHours));
console.log(hoursMap);
```

We need `Object.entries` to iterate over an object because an object is not an iterable. `question` is a map so we don't need it since map is an iterable.
```jsx
const question = new Map([
  ["question", "What is the best programming language in the world?"],
  [1, "C"],
  [2, "Java"],
  [3, "JavaScript"],
  ["correct", 3],
  [true, "Correct"],
  [false, "Try again!"],
]);

console.log(question.get("question"));
for (const [key, value] of question) {
  if(typeof key === "number") {
    console.log(`Answer ${key}: ${value}`);
  }
}
```

Convert `question` map to array with `[...question]` . We will get an array of arrays. We can use array methods on the map but create an array and use spread to not get array iterator. We will get an array of arrays with `entries()` and we will get an array with `keys()` and `values()`.
```jsx
const question = new Map([
  ["question", "What is the best programming language in the world?"],
  [1, "C"],
  [2, "Java"],
  [3, "JavaScript"],
  ["correct", 3],
  [true, "Correct"],
  [false, "Try again!"],
]);

console.log([...question]);
console.log([...question.entries()]);
console.log([...question.keys()]);
console.log([...question.values()]);
```

## Other Data Structures
`WeakMap` and `WeakSet` are data structures that are built-in. Data structures that are not built-in are stacks, queues, linked lists, trees and hash tables.

## What Data Structure To Use
Use arrays or sets for a simple list while use objects or maps for key value pairs and when we want to describe the values.

Use arrays when order is important, values can contain duplicates and data should be manipulated because arrays have many methods.

Use sets for unique values and for high performance.

Objects are easier write and to access because of `.` and `[]`. Use objects when functions are needed as methods or when working with JSON because object to map conversion is possible but not done a lot. `this` can be used in objects but not in maps.

Maps offer better performance, can have any data type, easy to iterate and get the size of the map. Keys can be other data types. Use maps when you need to simply map key to values.

## Strings
We can use `[]` to get a part of a string. They should be converted to numbers if they will be used in a calculation since they are still a part of a string.

We can use `length` property to get the length of the string.
```jsx
const plane = "A320";

console.log(plane[0]);
console.log(plane.length);
```
We can get the index of a part's first occurrence of a string with `indexOf` which starts from 0 just like in arrays and spaces are counted. `r` is at 6. `lastIndexOf` will get the last occurrence of the part of the string. Last `r` is at 10. We can use words but it is case sensitive. `Portugal` starts at 8. When word is not found, we will get `-1`.
```jsx
const airline = "TAP Air Portugal";
console.log(airline.indexOf("r"));
console.log(airline.lastIndexOf("r"));
console.log(airline.indexOf("Portugal"));
```

`slice()` accepts an argument which is the begin parameter. We will get the substring `Air Portugal` since `A` is at 4. Original string is not changed. It is because strings can't be mutated because it is a primitive. We need to store it first in a variable or an object to get the returned value. The other methods also return a new string.

We can put an end parameter to `slice()` and we will get `Air`. The end value is not included in the output returned. Length of output will be end value minus start value.

If an end parameter is not specified and only the start parameter is specified, the sliced output will be up to the end of the string. We can combine the methods to find the first and last word.

We can get the last two letters by using `-2`. We can get `AP Air Portuga` with `1` and `-1` in `slice()`.
```jsx
const airline = "TAP Air Portugal";
console.log(airline.slice(4));
console.log(airline.slice(4, 7));
console.log(airline.slice(0, airline.indexOf(" ")));
console.log(airline.slice(airline.lastIndexOf(" ") + 1));
console.log(airline.slice(-2));
console.log(airline.slice(1, -1));
```

All string methods return primitives even if the method is called on an object. JS will convert a string primitive to object to call the method then convert it back to a string which is boxing.
```jsx
console.log(new String("jonas"));
```

No arguments is needed. Make string all lowercase or all uppercase.
```jsx
const passenger = "jOnAS";
console.log(passenger.toLowerCase());
console.log(passenger.toUpperCase());
```

`trim()` will remove whitespaces and newlines at the start and end of the string. `trimStart` and `trimEnd` can be used to only remove whitespace at start only or at end only.

Since methods return string, they can be chained.
```jsx
const email = "   Hello@Jonas.Io \n";
console.log(email.toLowerCase().trim());
```

In `replace()`, first argument is the one we want to remove and the second argument is the one that will take its place in the string. Entire words can be replaced.

```jsx
const price = "288,97£";
console.log(price.replace("£", "$").replace(",", "."));
```

`replace()` will only change the first occurrence. `replaceAll()` changes all words.
```jsx
const message = "All passengers come to the boarding door 23. Boarding door 23!";
console.log(message.replace("door", "gate"));
console.log(message.replaceAll("door", "gate"));
```

Regular expression. Use opening and closing `/` then add `g` at the end which means global to use regular expression. Replace all occurrences. `replace()` is case sensitive.
```jsx
const message = "All passengers come to the boarding door 23. Boarding door 23!";
console.log(message.replace(/door/g, "gate"));
```

`includes()`, `startsWith()` and `endsWith()` will return boolean.
`includes()` will return true as long as string argument is inside the string.
`startsWith()` will return true if the exact string argument matches the start of the string.
`endsWith()` will return true if the exact string argument matches the end of the string.
```jsx
const plane = "Airbus A320neo";
console.log(plane.includes("A320"));

if (plane.startsWith("Airbus") && plane.endsWith("neo")) {
  console.log("Part of the new airbus family");
}
```

`split()` needs an argument which is the divider. All occurrences of the divider will be removed in the string and it will return an array of the split string parts.
`join()` needs an argument which is the divider then joins the array of strings into one string and it will put divider between the strings parts inside the output string. Must be used on an array of strings.
```jsx
const message1 = "a+very+nice+string";
console.log(message1.split("+"));
const message2 = ["apple", "orange"];
console.log(message2.join(" "));
```

Padding string. String will be 25 long including many `+` at the start of the string. It can be combined with `padEnd`.
```jsx
const message = "Go to gate 23!";
console.log(message.padStart(25, "+"));
console.log(message.padStart(20, "+").padEnd(30, "+"));
```

`repeat()` will return a longer string by repeating the string it is used on. It takes an argument which is the number of repetitions.
```jsx
const message = "Bad weather... All departures delayed... ";
console.log(message.repeat(5));
```

## Default Parameters
We can use expressions as default value. We can also use previous variables in expressions of default value. We can skip a default value by putting `undefined`.
```jsx
const foo = function (flightNum, numPassengers = 1, price = 199 * numPassengers) {
  console.log(flightNum, numPassengers, price);
};

foo("LH123");
foo("LH123", 2);
foo("LH123", undefined, 1000);
```

## Passing A Primitive And Passing An Object To Function
Passing a primitive type variable to a function as an argument will copy the value of that variable. THe original variable won't be modified.

Passing an object to a function as an argument will copy the reference of the object so changing a property will reflect in the original object because we passed a reference and not a value. The reference of the object is a value. There is no pass-by-reference in JS.

## First Class Functions
JS got first class functions to write higher order functions.

Functions are first citizens which means functions are treated as values.

Functions are just another "type" of object.

We can store functions in variables or object properties.

We can pass functions as arguments to other functions.

We can return functions from another function.

Functions are objects. Functions also got methods. The methods can be called on functions.

A higher order function is a function that `receives` another function as an argument or `returns` a new function or `both`.

A higher order function example is an add event listener and the function that is passed in is called a callback function because it will be called later.

## Name Property In Functions
Functions have a `name` property when they are passed as value to other functions. It will have the name of the value as the value of the variable.

When `showMessage` was passed as an argument, it is not called.
```jsx
const showMessage = function() {
  console.log("It will rain today");
}

const foo = function(fn) {
  console.log(fn.name);
};

foo(showMessage);
```

## Functions Returning Functions
The variable `greeting` can be accessed because of closures.

The value of `greeterHey` is the returned value which is the function.

We can also call the returned function by calling it with `greet`.
```jsx
const greet = (greeting) => {
  return (name) => {
    console.log(`${greeting} ${name}`);
  };
};
const greeterHey = greet("Hey");
greeterHey("Jonas");
greet("Hey")("Jonas");
```


Arrow functions.
```jsx
const greet = greeting => name => console.log(`${greeting} ${name}`);
const greeterHey = greet("Hey");
greeterHey("Jonas");
greet("Hey")("Jonas");
```

## Call Method
A function got a `call()` method where we can change to which object the `this` keyword will point to by manually or explicitly writing it. A `call()` method's first argument is the object which we want `this` to point to. The next arguments will be the normal arguments of the function call. The `call()` method will also call the function.

`book` will only be a copy of the function in `lufthansa` object. It is not a method anymore so `this` will become `undefined`.

`call()` will call the function and we can set the `this` to point to a different object.
```jsx
const lufthansa = {
  airline: "Lufthansa",
  iataCode: "LH",
  bookings: [],
  book(flightNum, name) {
    console.log(`${name} ${this.airline} ${this.iataCode}${flightNum}`);

    this.bookings.push({flight: `${this.iataCode}${flightNum}`, name});
  },
};

lufthansa.book(239, "Jonas Schmedtmann");
console.log(lufthansa);

const eurowings = {
  airline: "Eurowings",
  iataCode: "EW",
  bookings: [],
};

const book = lufthansa.book;

book(23, "Sarah Williams"); // error

book.call(eurowings, 23, "Sarah Williams");
console.log(eurowings);
```

## Apply Method
`apply()` method is similar to `call()` method. The difference is that the second and next arguments of `apply()` will be an array of the arguments that the function will take. `apply()` isn't commonly used.

We need to pass an array of arguments when using `apply()`. We can use `call()` instead and pass the arguments with `...`.
```jsx
const lufthansa = {
  airline: "Lufthansa",
  iataCode: "LH",
  bookings: [],
  book(flightNum, name) {
    console.log(`${name} ${this.airline} ${this.iataCode}${flightNum}`);

    this.bookings.push({flight: `${this.iataCode}${flightNum}`, name});
  },
};

lufthansa.book(239, "Jonas Schmedtmann");

const eurowings = {
  airline: "Eurowings",
  iataCode: "EW",
  bookings: [],
};

const book = lufthansa.book;

book(23, "Sarah Williams"); // error

book.call(eurowings, 23, "Sarah Williams");

const swiss = {
  airline: "Swiss Air Lines",
  iataCode: "LX",
  bookings: [],
};

const flightData = [583, "George Cooper];
book.apply(swiss, flightData);
console.log(swiss);

book.call(swiss, ...flightData);
```

## Bind Method
Just like in `call()` method, we can set the `this` keyword for any function call. `bind()` doesn't call the function right away. `bind()` will return a new function where the `this` keyword is bound.

We pass the value of `this` to `bind()`.

Instead of using `call()` all the time, we just need to use `bind()` once.
```jsx
const lufthansa = {
  airline: "Lufthansa",
  iataCode: "LH",
  bookings: [],
  book(flightNum, name) {
    console.log(`${name} ${this.airline} ${this.iataCode}${flightNum}`);

    this.bookings.push({flight: `${this.iataCode}${flightNum}`, name});
  },
};

const book = lufthansa.book;

const eurowings = {
  airline: "Eurowings",
  iataCode: "EW",
  bookings: [],
};

const swiss = {
  airline: "Swiss Air Lines",
  iataCode: "LX",
  bookings: [],
};

// eurowings will always be used as value of the this keyword
const bookEW = book.bind(eurowings); // no function will be called here
const bookLH = book.bind(lufthansa);
const bookEW = book.bind(swiss);

bookEW(23, "Steven Williams"); // this is a function call

// when we use call method, we can put the value of this keyword and add many arguments
// we can do that with bind method too and they will be set in stone
const bookEW23 = book.bind(eurowings, 23); // const bookEW23 = book.bind(eurowings, 23, "Jonas"); means we set in stone the name all the time
bookEW23("Jonas Schmedtmann");
bookEW23("Martha Cooper");

// lufthansa got 300 planes
lufthansa.planes = 300;

lufthansa.buyPlane = function () {
  console.log(this);

  this.plane++;
  console.log(this.planes);
}

document.querySelector(".buy").addEventListener("click", lufthansa.buyPlane.bind(lufthansa)); // we can't use document.querySelector(".buy").addEventListener("click", lufthansa.buyPlane); because it is the value of this keyword is the button element

// we can use null as value of this keyword if we only want to set in stone the parameter value
const addTax = (rate, value) => value + value * rate;
const addVAT = addTax.bind(null, 0.23);
console.log(addVAT(100));

// rewrite the function above but it returns a function
const addTaxRate = function(rate) {
  return function(value) {
    return value + value * rate;
  }
};

const addVAT2 = addTaxRate(0.23);
console.log(addVAT2(100));
```

Partial application is when some arguments of the original function are already predefined.