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

// non boolean is used as operand
// logical operators - can use any data type, they can return any data type and they do short circuiting or short circuit evaluation
// in or operator, if first value is truthy value, it will return that first value immediately, the other value won't even be evaluated
console.log(3 || "Jonas"); // result is 3
console.log("" || "Jonas"); // "" is falsy so second value is returned
console.log(true || 0); // true is returned
console.log(undefined || null); // undefined is falsy so null is returned
console.log(undefined || 0 || "" || "Hello" || 23 || null); // Hello is returned because it is the first truthy value
// we don't know if it exists
// const guests1 = restaurant.numGuests ? restaurant.numGuests : 10; // set a default value if it doesn't exist
// console.log(guests1);

// restaurant.numGuests = 23;
// const guests1 = restaurant.numGuests ? restaurant.numGuests : 10;
// console.log(guests1); // result is 23

// better way to set default values than with ternary operator or if else
// const guests2 = restaurant.numGuests || 10;
// console.log(guests2); // value is 10

restaurant.numGuests = 23;
const guests2 = restaurant.numGuests || 10;
console.log(guests2); // value is 23
// both solutions above will not work if the value of numGuests is 0
// solution to this is in the next lecture

// and operator
// and operator works in the opposite way of or operator
// the and operator short circuits or chooses the first value that is falsy and immediately returns the falsy value without even evaluating the second operand
// or operator short circuts when the first value is true
// when it is truthy, the evaluation continues and the last value is returned
console.log(0 && "Jonas");
console.log(7 && "Jonas");
// Hello and 23 are truthy values so the evaluation continues but null is not so it short circuits and stops evaluating
console.log("Hello" && 23 && null && "Jonas"); // null is result
// we're checking if the method exists, if it does exist, we want to call it
if (restaurant.orderPizza) {
  restaurant.orderPizza("mushrooms", "spinach");
}

// this works without if statement but hard to read
// we can put anything in the second value, not just a single value, so we can call a function in the second operand
restaurant.orderPizza && restaurant.orderPizza("mushrooms", "spinach");

// last value will be returned in or operator if all values are falsy
// and operator will return the first falsy value or the last value if all are truthy value
// we can set default values with or operator
```
