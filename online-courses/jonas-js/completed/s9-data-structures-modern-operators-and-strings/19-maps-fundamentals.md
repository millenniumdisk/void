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
// maps are more useful than sets
// maps - used to map values to keys
// just like in object, data is stored in key value pairs in maps
// the difference between objects and maps is in maps, the keys can have any type
// in objects, the keys are always strings
// maps - keys can be objects, arrays or other maps
// restaurant map
// we create a constructor
// the easiest way to create a map is to create an empty map
const rest = new Map();
// to fill the map, use set method
// key name and name of restaurant
rest.set("name", "Classico Italiano"); // similar to add method in sets, both allow us to add a new element to the data structure
// any data type
// restaurant has 2 locations
// create a key with a number
rest.set(1, "Firenze, Italy");
rest.set(2, "Lisbon, Italy");
// set method returns the updated map
console.log(rest.set(2, "Lisbon, Portugal"));
// can chain
rest.set("categories",  ['Italian', 'Pizzeria', 'Vegetarian', 'Organic']).set("open", 11).set("close", 23).set(true, "We are open :D").set(false, "We are closed :(");
// get method to read data in map
console.log(rest.get("name")); // name of key
console.log(rest.get(true));
// console.log(rest.get("true")); // error
// console.log(rest.get("1")); // error
console.log(rest.get(1)); // error

const time = 21; // 9 pm
// const time = 8; // close
// pass true
console.log(rest.get(time > rest.get("open") && time < rest.get("close"))); // not readable
// true if it exist
console.log(rest.has("categories"));
// delete elements based on key
rest.delete(2); // remove second location
// use array as key
rest.set([1, 2], "Test");
console.log(rest);
// comparing this to objects, we can also delete properties from objects by using the delete operator but it is a slow process
// objects also got a has method which is hasOwnProperty
// remove elements from the map
// console.log(rest.clear);
console.log(rest.size);
// try to get data with array key
console.log(rest.get([1, 2])); // error since it is not the same array object in the set method (primitives vs. objects when js works behind the scene) [not the same object in the heap or object in memory]

// use a variable to make it work
const arr = [1, 2];
console.log(rest.get(arr)); // arr refer to the same place in memory
// dom elements - special kind of object
// result of querySelector is object, let's say it is the heading
rest.set(document.querySelector("h1"), "Heading"); // h1 is now key



```