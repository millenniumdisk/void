# Destructuring Objects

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

  // orderDelivery: function(obj) {
  //   console.log(obj);
  // },

  // orderDelivery: function({starterIndex, mainIndex, time, address}) { // do destructuring right away in parameters location
  //   console.log(`Order received! ${this.starterMenu[starterIndex]} and ${this.mainMenu[mainIndex]} will be delivered to ${address} at ${time}`);
  // },

  // do destructuring right away in parameters location with default values
  orderDelivery: function({
    starterIndex = 1,
    mainIndex = 0,
    time = "20:00",
    address,
  }) {
    console.log(`Order received! ${this.starterMenu[starterIndex]} and ${this.mainMenu[mainIndex]} will be delivered to ${address} at ${time}`);
  },
};

// function call and pass an object to function
restaurant.orderDelivery({
  time: "22:30",
  address: "Via del Sole, 21",
  mainIndex: 2,
  starterIndex: 2,
});

// another function call
restaurant.orderDelivery({
  address: "Via del Sole, 21",
  starterIndex: 1,
});

// we use curly braces to destructure objects because it is what we use to create objects then use variable names that is exactly the same as properties of the object
const {name, openingHours, categories} = restaurant; // 3 new variables are created
console.log(name, openingHours, categories); // useful for dealing with result of an api call or get data from another web application like weather data or data about movies

// use : to change name of variable
const {
  name: restaurantName,
  openingHours: hours,
  categories: tags,
} = restaurant;
console.log(restaurantName, hours, tags);

// variables can have default values if properties doesn't exist in the object or else it will be undefined
const {menu = [], starterMenu: starters = []} = restaurant;
console.log(menu, starters);

// mutating variables is the same as change the values of variables like swapping data in two variables like in previous example
// using curly braces should be inside parenthesis because javascript expects curly braces to contain a codeblock
let a = 111;
let b = 999;
const obj = {a: 23, b: 7, c: 14};
({a, b} = obj);
console.log(a,b);

// nested objects
// we want two variables so below isn't what we will use
const {fri} = openingHours;
console.log(fri);
// destructure the inner object by using the exact name of the property
const {fri: {open, close}} = openingHours;
console.log(open, close);

const {fri: {open: o, close: c}} = openingHours;
console.log(o, c);
```