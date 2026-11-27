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
// we can compute property names instead of writing them manually
const weekdays = ["mon", "tue", "wed", "thu", "fri", "sat", "sun"];
//const hours = {
const openingHours: {
    // we could use destructuring here
    [weekdays[3]]: { // we can put any expression here
      open: 12,
      close: 22,
    },
    [weekdays[4]]: {
      open: 11,
      close: 23,
    },
    [weekdays[5]]: { // we can compute the name in other way
      open: 0, // Open 24 hours
      //close: 24,
      close: 24,
    },
};

// Data needed for first part of the section
const restaurant = {
  name: 'Classico Italiano',
  location: 'Via Angelo Tavanti 23, Firenze, Italy',
  categories: ['Italian', 'Pizzeria', 'Vegetarian', 'Organic'],
  starterMenu: ['Focaccia', 'Bruschetta', 'Garlic Bread', 'Caprese Salad'],
  mainMenu: ['Pizza', 'Pasta', 'Risotto'],
  // before we can write better way of writing an object as a property
  // we want the property name to be openingHours
  // we need it to be equal to the name of the object outside
  // openingHours: openingHours,

  // openingHours, // no need to write the save variable name again
  // changed openingHours to hours
  hours,

  order(starterIndex, mainIndex) {
        return [this.starterMenu[starterIndex], this.mainMenu[mainIndex]];
  },

  orderDelivery({ // we don't need to use function when writing properties as function expressions
    starterIndex = 1,
    mainIndex = 0,
    time = "20:00",
    address,
  }) {
    console.log(`Order received! ${this.starterMenu[starterIndex]} and ${this.mainMenu[mainIndex]} will be delivered to ${address} at ${time}`);
  },

  orderPasta(ing1, ing2, ing3) {
    console.log(`Here is your delicious pasta with ${ing1}, ${ing2} and ${ing3}`);
  },

  orderPizza(mainIngredient, ...otherIngredients) {
    console.log(mainIngredient, otherIngredients);
  },
};

// there is another way of populating a new map without using the set method
// it is preferrable than set method because set method is hard to use when there are many elements

// create a quiz
// we can pass an array inside curly braces
// the array will contain multiple arrays
// each array will have a key as first item and value as second item
// question map
// options for the answers by using numbers
// success message and error message
const question = new Map() {[
	["question", "What is the best programming language in the world?"],
	[1, "C"],
	[2, "Java"],
	[3, "JavaScript"],
	["correct", 3],
	[true, "Correct!"],
	[false, "Try again!"],
]};
console.log(question);
// when we keep adding new elements programmatically using code, set method is the way to go
// the array of arrays is similar to Object.entries
console.log(Object.entries(openingHours));
// convert objects to maps
const hoursMap = new Map(Object.entries(openingHours));
// iteration is possible on maps because maps are also iterables
// for loop for object needed object.entries but not for maps because objects are not iterables
// print if number
// get value with question key with get method
console.log(question.get("question"))
for (const [key, value] of question) {
	if(typeof key === "number")
		console.log(`Answer ${key}: ${value});
}
const answer = Number(prompt("Your answer"));
console.log(answer);

//question.get("correct") === answer; will return true which we can use true as key of message success
console.log(question.get(question.get("correct") === answer));
// convert map to array
// build a new array then unpack
console.log([...question]);
// console.log(question.entries());
// console.log(question.keys());
// console.log(question.values());
// they will return an iterator so use ...
console.log(...question.keys());
console.log(...question.values());
```