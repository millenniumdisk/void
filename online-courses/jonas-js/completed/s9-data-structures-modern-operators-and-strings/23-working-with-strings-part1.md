```js

'use strict';

// Data needed for a later exercise
const flights =
  '_Delayed_Departure;fao93766109;txl2133758440;11:25+_Arrival;bru0943384722;fao93766109;11:45+_Delayed_Arrival;hel7439299980;fao93766109;12:05+_Departure;fao93766109;lis2323639855;12:30';

const italianFoods = new Set([
  'pasta',
  'gnocchi',
  'tomatoes',
  'olive oil',
  'garlic',
  'basil',
]);

const mexicanFoods = new Set([
  'tortillas',
  'beans',
  'rice',
  'tomatoes',
  'avocado',
  'garlic',
]);

// Data needed for first part of the section
const restaurant = {
  name: 'Classico Italiano',
  location: 'Via Angelo Tavanti 23, Firenze, Italy',
  categories: ['Italian', 'Pizzeria', 'Vegetarian', 'Organic'],
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],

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

  order: function(starterIndex, mainIndex) {
        return [this.starterMenu[starterIndex], this.mainMenu[mainIndex]];
  },

  orderDelivery: function({
    starterIndex = 1,
    mainIndex = 0,
    time = "20:00",
    address,
  }) {
    console.log(`Order received! ${this.starterMenu[starterIndex]} and ${this.mainMenu[mainIndex]} will be delivered to ${address} at ${time}`);
  },

  orderPasta: function(ing1, ing2, ing3) {
    console.log(`Here is your delicious pasta with ${ing1}, ${ing2} and ${ing3}`);
  },

  orderPizza: function(mainIngredient, ...otherIngredients) {
    console.log(mainIngredient, otherIngredients);
  },
};

const airline = "TAP Air Portugal";
const plane = "A320";

console.log(plane[0]);
console.log(plane[1]);
console.log(plane[2]);
console.log("B737"[0]);

console.log(airline.length);
console.log("B737".length);

// string methods
// get position of a letter
// get first occurrence
console.log(airline.indexOf("r"));
// get the last one
console.log(airline.lastIndexOf("r"));
// search for entire words
// case sensitive
console.log(airline.indexOf("Portugal"));
// use index from methods to extract part of a string with slice method
// slice method needs indexes as arguments
// get string starting at 4
// Air Portugal
// we get a substring - a part of original string
// original string is not changed
// it is impossible to mutate strings since they are primitive
// if we want to use the returned string, we need to use a variable to store it or a data structure can be used instead of a variable
// methods return a new string
console.log(airline.slice(4));
// end parameter is 7
// we get Air
// end value is not included in the returned string
// length of returned string is end minus beginning so 7 - 4 = 3, Air length is 3
console.log(airline.slice(4, 7));
// get first word by giving index of where first occurrence of space is as end value
console.log(airline.slice(0, airline.indexOf(" ")));
// we don't need to specify second parameter to tell the end of last word since it will take everything else
// we need to + 1 to avoid getting space character
// get last occurrence of space character to get last word
console.log(airline.slice(airline.lastIndexOf(" ") + 1));
// get last two letters
console.log(airline.slice(-2));
// get the whole string but remove first and last letter
console.log(airline.slice(1, -1));

const checkMiddleSeat = function(seat) {
	// B and E are middle seats
	const s = seat.slice(-1);
	if(s === "B" || s === "E")
		console.log("You got the middle seat.");
	else
		console.log("You got lucky.");
}

checkMiddleSeat("11B");

// we can use methods on strings because javascript uses boxing where a string is converted to object and methods are used on the object

// javascript calls the String method and it will look like an object
console.log(new String("jonas"));
// it is now an object
console.log(typeof new String("jonas"));
// after converting behind the scenes, the object is converted back to a regular string primitive
// all string methods return primitives even if called on a string object

// when we use a string method on a string object, we will get a primitive
console.log(typeof new String("jonas").slice(1));
```