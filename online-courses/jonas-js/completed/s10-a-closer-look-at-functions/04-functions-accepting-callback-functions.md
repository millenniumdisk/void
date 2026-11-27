```js

'use strict';

// use regular expression to change space to no space
const oneWord = function(str) {
	return str.replace(/ /g, '').toLowerCase();
};

// first word is the only all uppercase
const upperFirstWord = function(str) {
	const [first, ...others] = str.split(" ");
	return [first.toUpperCase(), ...others].join(" ");
};

// higher order function
// fn is a function
const transformer = (str, fn) {
	console.log(`Original string: ${str}`);
	console.log(`Transformed string: ${fn(str)}`);
	console.log(`Transformed by: ${fn.name}`);
}

transformer("JavaScript is the best!", upperFirstWord);
transformer("JavaScript is the best!", oneWord);

const high5 = function() {
	console.log("emoji");
}

// high5 is also the event listener or event handler but it is the callback function also
// addEventListener is a higher order function
document.body.addEventListener('click', high5);

["Jonas", "Martha", "Adam"].forEach(high5); // 3 times emoji will apear

// javascript uses callbacks all the time

// abstraction is the hiding of code implementation because we don't really care about all that detail which allows us to think about problems at a higher more abstract level

// transformer function only wants to transform a string, it doesn't care how it should do it

// that is why the body of oneWord and upperFirstWord functions are in separate functions because we want abstraction in transformer function

// transformer is delegating the string transformation to the other lower level functions that is why transformer is called higher order function, lower order or low level functions are not real names or terminology but only used for explanation

// addEventListener would have no idea what to do whenever the click event happens that is why there is a callback function to tell the addEventListener function what to do
```