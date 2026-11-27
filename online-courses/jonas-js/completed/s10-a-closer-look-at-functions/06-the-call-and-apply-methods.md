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

```