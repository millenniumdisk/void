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
// no need for arguments
console.log(airline.toLowerCase()); // all letters will become lowercase
console.log(airline.toUpperCase());

// user got a typo
// we fix it
const passenger = "jOnAS";
const passengerLower = passenger.toLowerCase();
// don't include first letter in slice method by using 1 as argument and then get the rest of the letters
const passengerCorrect = passenger.Lower[0].toUpperCase() + passengerLower.slice(1);
console.log(passengerCorrect);

// comparing emails
const email = "hello@jonas.io";
const loginEmail = "   Hello@Jonas.Io \n";

// const lowerEmail = loginEmail.toLowerCase();
// const trimmedEmail = lowerEmail.trim(); // remove spaces and whitespace like newline
// console.log(trimmedEmail);
const normalizedEmail = loginEmail.toLowerCase().trim(); // first method returns a string
console.log(normalizedEmail);
// there is also trimStart and trimEnd where only the start or only the end are trimmed

// replacing
// great britain pounds
const priceGB = "288,97E";
const priceUS = priceGB.replace("E", "$").replace(",", ".");
console.log(priceUS);

const announcement = "All passengers come to boarding door 23. Boarding door 23!;

console.log(announcement.replace("door", "gate")); // only change the first occurrence
console.log(announcement.replaceAll("door", "gate")); // change all occurrences

// regular expression use /
// g for global so all occurences will be targeted
console.log(announcement.replace(/door/g, "gate"));
// replaceAll is case sensitive like all string methods

// returns booleans, includes, startsWith and endsWith
// const plane = "A320neo";
// const plane = "Airbus A320neo";
const plane = "Airbus A320";
console.log(plane.includes("A320")); // true
console.log(plane.includes("Boeing"));

console.log(plane.startsWith("Air")); // true with Airbus, it doesn't need to match the entire word
console.log(plane.startsWith("Ai"));
console.log(plane.startsWith("Aib"));
// A320 is still true even if it in the middile as long as it can be searched

// check if new
if (plane.startsWith("Airbus") && plane.endsWith("neo")) {
	console.log("Part of the NEW Airbus family");
}

// check if baggage is allowed in plane

// always make data from user to be lowercase first
const checkBaggage = function(items) {
	const baggage = items.toLowercase();
	if(baggage.includes("knife") || baggage.includes("gun")) {
		console.log("You are NOT allowed on board");
	} else {
		console.log("Welcome aboard!");
	}
}
// let's say they like to write with the first letter of a word in uppercase
checkBaggage("I have a laptop, some Food and a pocket Knife");
checkBaggage("Socks and camera");
checkBaggage("Got some snacks and a gun for protection");

```