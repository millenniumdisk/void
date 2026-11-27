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
// for of loop to loop over an array which is an iterable
// we can also loop over objects which are not iterables but in an indirect way

// we have different options depending on what we want to loop over
// do we want to loop over the object's property names over the values or both

// loop over property names (also called keys)
// we will still use for of loop to loop over the array but in an indirect way so we're not actually looping over the object itself
// property names
const properties = Object.keys(openingHours);
console.log(properties); // array
// console.log(`We are open on ${properties.length} days`);
const openStr = `We are open on ${properties.length} days: `;
// for (const day of Object.keys(openingHours)) {
//     console.log(day);
// }
// for (const day of properties) {
//     console.log(day);
// }
for (const day of properties) {
    openStr += `${day}, `;
}
console.log(openStr);

// property values
const values =  Object.values(openingHours);
console.log(values);

// to loop over the entire object, we need the entries - names and values together
// menu.entries() is an array and will give index and element, if used on objects, it will return the key and value, it works differently on objects because it's not going to be a method tha twe call on the object itself

// the distinction between the array and object is important as we loop over the entire object
// entire object
const entries = Object.entries(openingHours);
// console.log(entires); // we get an array

// for (const x of entries) {
//     console.log(x);
// }


// for (const [key, value] of entries) {
//     console.log(`On ${key} we open at ${open} and close at ${close}`);
// }

// value is an object so we can destructure
for (const [day, {open, close}] of entries) {
    console.log(`On ${day} we open at ${open} and close at ${close}`);
}
```