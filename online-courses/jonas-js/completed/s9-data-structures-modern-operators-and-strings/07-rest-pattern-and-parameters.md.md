# Rest Pattern and Parameters

rest pattern and rest parameters

rest pattern looks exactly like the spread operator but it does the opposite of the spread operator

we used the spread operator to build new arrays or to pass multiple values into a function

we used the spread operator to expand an array into individual elements

the rest pattern uses the exact same syntax to collect multiple elements and condense them into an array

spread operator - unpack an array
rest - pack elements into an array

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

// spread because on right side of =
const arr = [1, 2, ...[3, 4]]; // spread operator

// we can use it on the left side and with destructuring
const [a, b, ...others] = [1, 2, 3, 4, 5]; // rest syntax because left of =
// others will collect the elements that are unused in the destructuring assignment
console.log(a, b, others); // others is an array

// rest pattern should be last in the destructuring so js knows when it will collect the rest of the unused elements
const [pizza, , risotto, ...otherFood] = [...restaurant.mainMenu, ...restaurant.starterMenu,];
// error, the rest element should be the last element, not bread and rest element should only be one in a destructuring
// const [pizza, , risotto, ...otherFood, bread] = [...restaurant.mainMenu, ...restaurant.starterMenu,];
console.log(pizza, risotto, otherFood);

// rest pattern also works on objects
// the remaining elements will be collected into a new object, not a new array
const {sat, ...weekdays} = restaurant.openingHours; //weekdays collected the rest of the properties into its own object
console.log(weekdays);

// functions
// we use rest pattern but it is called rest parameters here because used in functions
// rest syntax
// rest arguments
// const add = function(...numbers) {
//     console.log(numbers)
// }
//rest argument
// rest parameter syntax
const add = function(...numbers) {
    let sum = 0;
    for(let i = 0; i < numbers.length; i++)
        sum += numbers[i];
    console.log(sum);
}
// spread operator - expand
// rest syntax - compress
add(2, 3); // pack into one array the individual values received by function
add(5, 3, 7, 2);
add(8, 2, 5, 3, 2, 1, 4);

// use add function to individual elements
const x = [23, 5, 7];
add(...x); // spread

// the function can accept arrays and also can accept single values separated by comma if add function is used with rest syntax instead of making a function that can accept an array
// it is natural to pass as many arguments to the function without having to deal with arrays if we don't want to
restaurant.orderPizza("mushrooms", "onion", "olives", "spinach"); // we can specify as many arguments as we want
restaurant.orderPizza("mushrooms"); // second parameter is an empty array

// spread operator - used in values separated by commas
// rest syntax - used in variables separated by commas
```