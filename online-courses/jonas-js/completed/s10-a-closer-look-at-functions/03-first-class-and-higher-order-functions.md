javascript has first class functions which enables us to write higher order functions

first class functions - functions are first citizens -> functions are treated as values

functions are just another type of objects in javascript

objects are values, functions are values too

store functions in variables or object properties

function value can be stored wherever we like
```js
// function expression
const add = (a, b) => a + b;

const counter = {
	value: 23,
	// object method
	inc: function() {this.value++;}
}

// pass functions as arguments to other functions
// event listener or event handlers to dom objects
// addEventListener is the higher order function because it receives another function as an input
// a function that is passed in is a callback function
// callback function will be called later by the higher order function
// addEventListener will call gree callback later as soon as the click event happens
// greet function is saying, don't call greet yet but call greet back once you're ready
const greet = () => console.log("Hey Jonas");
btnClose.addEventListener('click', greet);

// we can also return a function from another function
// functions are objects so there are also function methods (methods that we can call on functions)
counter.inc.bind(someOtherObject);

// javascript has first class functions so it is possible for us to use and write higher order functions

// higher order function - either a function that receives another function as an argument or a function that returns a new function or both - only possible because of first class functions	

// functions are just another type of object

// count is a higher order function - a function that returns another function
function count() {
	let counter = 0;
	return function() {
		counter++;
	};
}

// first class functions is just a feature, a programming language may have it or not, it just means that all functions are values, there are no first class functions in practice, there are higher order functions in practice because the language supports first class functions
```