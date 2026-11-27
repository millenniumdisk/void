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

// we can convert sets to arrays and arrays to sets

// method caller can be mexicanFoods
const commonFoods = italianFoods.intersection(mexicanFoods);
console.log("Intersection: ", commonFoods);
// arrays were converted to sets which are italianFoods and mexicanFoods
// new browser is needed
// method caller can be any
// get all items in one place but no duplicates
const italianMexicanFusion = italianFoods.union(mexicanFoods);
console.log("Union: ", italianMexicanFusion);
// same result with arrays then conversion
console.log([new Set([...italianFoods, ...mexicanFoods])]);
// remove the common ingredients from the first set
const uniqueItalianFoods = italianFoods.difference(mexicanFoods);
console.log("Difference Italian: ", uniqueItalianFoods);
// get mexican ingredients without common ingredients
const uniqueMexicanFoods = mexicanFoods.difference(italianFoods);
console.log("Difference Mexican: ", uniqueMexicanFoods);
// method caller can be any
// get the items in first set and second set but not the common ingredients
const uniqueItalianAndMexicanFoods = italianFoods.symmetricDifference(mexicanFoods);
console.log(uniqueItalianAndMexicanFoods);
// check if one of the sets contains the other set
// issubsetof issupersetof isdisjointfrom all give boolean result
// since they have common ingredients, result is false
console.log(italianFoods.isDisjointFrom(mexicanFoods));

```