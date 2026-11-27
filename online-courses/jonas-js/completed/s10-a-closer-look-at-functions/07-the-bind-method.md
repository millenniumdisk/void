```js

'use strict';

const lufthansa = {
	airline: "Lufthansa",
	iataCode: "LH",
	bookings: [], // an array of bookings inside the object
	// book: function() {}
	// enchanced object literal syntax
	book(flightNum, name) {
		console.log(`${name} booked a seat on ${this.airline}`);
		this.bookings.push({flight: `${this.iataCode}${flightNum}`, name})
	},
};
// this points to the object because that object is what called the book method
lufthansa.book(239, "Jonas Schmedtmann");
lufthansa.book(635, "John Smith");

// new airline
const eurowings = {
	airline: "Eurowings",
	iataCode: "EW",
	bookings: [],
};

// take the method and store it in an external function then we can reuse that function for all of the different airlines

const book = lufthansa.book;
// book function is now just a regular function call where this keyword points to undefined
// book function is a copy but it is not a method anymore, it is a function
// this keyword depends on how the function is called
// book(23, "Sarah Williams");

// we need to tell javascript explicitly what the this keyword should be like
// if we want to book a lufthansa flight, the this keyword should point to lufthansa but if we want to book a eurowings flight, the this keyword should point to eurowings
// we can tell javascript manually what the this keyword is by using three function methods, call, apply and bind

// we need to use call method
// function is just an object and objects have methods
// first argument is what we want the this keyword to point to
book.call(eurowings, 23, "Sarah Williams");
console.log(eurowings);
// we did not call the book function ourselves, instead we called the call method which will call the book function with the this keyword set to eurowings
// the next arguments are the arguments of the original function
book.call(lufthansa, 239, "Mary Cooper");
console.log(lufthansa);
// we now have a way of manually the this keyword using the call method

// we need to use the exact property names for another airline
const swiss = {
	airline: "Swiss Air Lines",
	iataCode: "LX",
	bookings: [],
};

book.call(swiss, 583, "Mary Cooper");

// apply method does the same thing but apply method doesn't receive a list of arguments after the this keyword
// it is gonna take an array of arguments and then pass it to the function
const flightData = [583, "George Cooper"];
book.apply(swiss, flightData);
console.log(swiss);
// apply method isn't used anymore in modern javascript because we have a better way of doing the same thing

book.call(swiss, ...flightData);


// just like the call method, bind method also allows us to manually set the this keyword for any function call

// the difference is that bind doesn't immediately call the function, instead it returns a new function where the this keyword is bound, so it's set to whatever value we pass into bind

// let's say we need to use the book function for eurowings all the time

// book.call(eurowings, 23, "Sarah Williams");

// use the bind method to create a new function with the this keyword also set to eurowings
// bind will not call the book function, instead it will return a new function where this keyword will always be set to eurowings
const bookEW = book.bind(eurowings);
// define the this keyword once and then from this point on, we can always use these functions
const bookLH = book.bind(lufthansa);
const bookLX = book.bind(swiss);
// use the function
// looks like the normal book function call again

bookEW(23, "Steven Williams");
// the bookEW function already has the this keyword set in stone
// the signature or name of the parameters is back to being the flight number and passenger name
// do it for all airlines
// it is easier to book a flight for each of the airlines if we have to do it multiple times, so instead of having to use a call all the time, we can just do bind once

// in the call method, we can pass multiple arguments besides the this keyword, we can do the same with bind method and then all of those arguments will also be set in stone, so they will be defined and the function will then always be called with these same arguments
// for ex., we could use bind to create a function for one specific airline and a specific flight number
// all remaining function only needs a name
const bookEW23 = book.bind(eurowings, 23);
// const bookEW23 = book.bind(eurowings, 23, "Jonas"); // book always for jonas
bookEW23("Jonas Schmedtmann");
bookEW23("Martha Cooper");
// partial application = some arguments are already written

// use objects with event listeners
lufthansa.planes = 300;
lufthansa.buyPlane = function() {
	console.log(this);
	this.planes++;
	console.log(this.planes);
};
// second argument is the handler function, addEventListener is the higher order function which receives a callback function
// clicking the button will give an error because this keyword is now the button (whatever calls the this keyword is what this keyword points to)
// lufthansa.buyPlane(); // works normally because the object is the one calling the function
// the event listener function is the one calling the function, so the button becomes the this keyword
// we need to pass in a function but not call it
// bind is gonna return a new function
// we set the this keyword to lufthansa in bind method
document.querySelector('.buy').addEventListener('click', lufthansa.buyPlane.bind(lufthansa));

// partial application
const addTax = (rate, value) => value + value * rate;
console.log(addTax(0.1, 200));
// let's say there is one tax that we use all the time
// we don't care about the this keyword
// it can be other value because nothing will happen with it but standard is null
// set rate in stone
// the order of arguments is important
// this is like default arguments but this is creating a new specific function based on a general function
const addVAT = addTax.bind(null, 0.23);
console.log(addVAT(100));

// arrow function can be used but will be confusing
const addTaxRate = function(rate) {
	return function(value) {
		return value + value * rate;
	}
}
const addVAT2 = addTaxRate(0.23);
console.log(addVAT2(100));
```