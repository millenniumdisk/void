```js

'use strict';

const greet = function(greeting) {
	return function(name) {
		console.log(`${greeting} ${name}`);
	}
}

// the value greeterHey is now a function
// greeterHey is now the function(name) near return
const greeterHey = greet("Hey");
greeterHey("Jonas");
greeterHey("Steven");
// greeting variable in greet function works because of closure
// greet function returned a function that we stored in greeterHey variable and the variable is now just a function that we can call
// we can do it all in one go
greet("Hello")("Jonas");

// arrow function returning another arrow function
const greetArr = greeting => name => console.log(`${greeting} ${name}`);

greetArr("Hi")("Jonas");
```