# The Spread Operator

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
  }
};

// use ... to expand an array into all its elements
// unpacking an array
const arr = [7, 8, 9];
const badNewArr = [1, 2, arr[0], arr[2], arr[2]]; // new array with some new elements at the beginning
console.log(badNewArr);

//... to expand array into its individual elements
const newArr = [1, 2, ...arr]; // take all the values out of the array and write them individually
// const newArr = [1, 2, arr]; // we will have an array inside an array
console.log(newArr);

// ...newArr is the same as 1, 2, 7, 8, 9
console.log(...newArr); // show individual elements of the array
console.log(1, 2, 7, 8, 9);

// use [] to create new arrays
const newMenu = [...restaurant.mainMenu, "Gnocci"]; // not manipulating mainMenu array but building a new array
console.log(newMenu);

// ... takes all the elements from the array and doesn't create new variables and can only be used where we write values separated by commas

// ... is used to create shallow copies and to merge two arrays together

// copy array
// similar to object . assign
const mainMenuCopy = [...restaurant.mainmenu]; // shallow copy

// join two arrays or more
const menu = [...restaurant.starterMenu, ...restaurant.mainMenu];
console.log(menu)

// ... works on all iterables (strings, maps, sets, arrays but not objects so most built-in data structures in js)

// we can use ... when building an array or when passing values to a function 
const str = "Jonas";
const letters = [...str, " ", "S."];
console.log(letters);
console.log(...str);
console.log("j", "o");
console.log(`${...str} Schmedtmann`); // we can't build a string using a template literal because it is not a place that expects multiple values separated by a comma

// example
const ingredients = [prompt("Let\'s make pasta! Ingredient 1?"), prompt("Let\'s make pasta! Ingredient 2?"), prompt("Let\'s make pasta! Ingredient 3?")]
console.log(ingredients);


// restaurant.orderPasta(ingredients[0], ingredients[1], ingredients[2]);
restaurant.orderPasta(...ingredients);

// ... now works on objects even if objects are not iterables
// objects
const newRestaurant = {foundedIn: 1998, ...restaurant, founder: "Guiseppe"};
console.log(newRestaurant);

// shallow copies of objects instead of using object . assign
const restaurantCopy = {...restaurant};
restaurantCopy.name = "Ristorante Roma";
// different names
console.log(restaurantCopy.name);
console.log(restaurant.name);
```