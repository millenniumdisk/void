# logical assignment operators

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

const rest1 = {
    name: "Capri",
    // numGuests: 20,
    numGuests: 0,
};

const rest2 = {
    name: "La Piazza",
    owner: "Giovanni Rossi",
};

// we want to add default value of num of guest to all restaurant objects
// rest1.numGuests = rest1.numGuests || 10;
// rest2.numGuests = rest2.numGuests || 10;
// or assignment operator
// rest1.numGuests ||= 10; // this and below is the same as the two above
// rest2.numGuests ||= 10; // it doesn't exist so it is falsy value and it will get 10
// console.log(rest1); // it will still have the same problem of ignoring 0 if it is the true value of numGuests
// console.log(rest2);

// logical nullish coalescing operator
rest1.numGuests ??= 10;
rest2.numGuests ??= 10;
// we want to anonymize the owner if there is one
// rest1.owner = rest1.owner && "<ANONYMOUS>"; //if first value is falsy, it is returned right away
// rest2.owner = rest2.owner && "<ANONYMOUS>"; // if first value is truthy, evaluation will continue and last value is returned
rest1.owner &&= "<ANONYMOUS>"; // value before is undefined but now it is not there because of &&= (value is falsy)
rest2.owner &&= "<ANONYMOUS>"; // logical and assignment operator - assign a value to a variable if it is truthy
console.log(rest1); 
console.log(rest2);
```