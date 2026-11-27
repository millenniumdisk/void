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
// const openingHours: {
const hours = {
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

// check if openingHours and mon exist
if (restaurant.openingHours && restaurant.openingHours.mon)
    console.log(restaurant.openingHours.mon.open); // get the hour it is open ex. 10 AM

// console.log(restaurant.openingHours.mon.open); // check to see result
// optional chaining
// if mon does not exist then return undefine right away
// if it is not nullish value then it exist so zero and empty string means it exist
console.log(restaurant.openingHours.mon?.open);

// does openingHours exist?
// if openingHours doesn't exist, then the mon property won't be read
// we won't get error but we will get undefined if openingHours doesn't exist
console.log(restaurant.openingHours?.mon?.open);

// example
const days = ["mon", "tue", "wed", "thu", "fri", "sat", "sun"];
for(const day of days) {
    console.log(day);
    // we can't use day because it is not an actual property name of the object
    // restaurant.openingHours.day
    // we need to use the brackets notation if we want to use a variable name as the property name
    // same as below
    // openingHours.mon
    // using or operator instead of ?? is not good because zero is falsy value
    const open = restaurant.openingHours[day]?.open ?? "closed";
    console.log(`"On ${day}, we open at ${open}`);
}

// optional chaining also work on methods
// if method exists before we call it
console.log(restaurant.order?.(0, 1) ?? "Method does not exist");
console.log(restaurant.orderRisotto?.(0, 1) ?? "Method does not exist");

// optional chaining also work on arrays
// check if array is empty
const users = [{name: "Jonas", email: "hello@jonas.io"}];
// for testing
// const users = [];

// get name of the first element in array
// only if first element exist, then take its name

console.log(users[0]?.name ?? "User array empty");

```