# 01-destructuring-arrays

```js

'use strict'

// use live-server command in vscode
const restaurant = {
    name: “Classico Italiano”,
    location: “Via Angelo Tavanti 23, Firenze, Italy”,
    categories: [”Italian”, “Pizzeria”, “Vegetarian”, “Organic”],
    starterMenu: [”Focaccia”, “Bruschetta”, “Garlic Bread”, “Caprese Salad”],
    mainMenu: [”Pizza”, “Pasta”, “Risotto”],
    order: function(starterIndex, mainIndex) {
        return [this.starterMenu[starterIndex], this.mainMenu[mainIndex]];
    },
};

// destructuring or unpacking array
const arr = [2, 3, 4];
const a = arr[0];
const b = arr[1];
const c = arr[2];

const [x, y, z] = arr; // destructuring or unpacking
console.log(x, y, z);
console.log(arr); // original array is not affected with destructuring (original array is not destroyed)

// categories is an array inside restaurant object
const [first, second] = restaurant.categories; // not all elements need to be taken out of the array
console.log(first, second; // italian and pizzeria only the first two by the order of elements

// leave a hole to skip a value
const [value1, , value2] = restaurant.categories;
console.log(value1, value2); // italian and vegetarian so second element is skipped

// swap with temp

let [main, , secondary] = restaurant.categories;
console.log(main, secondary);

const temp = main;
main = secondary;
secondary = temp;

console.log(main, secondary);

//swap without temp

[main, secondary] = [secondary, main];
console.log(main, secondary);

// return an array with a function and destructure it

const [starter, mainCourse] = restaurant.order(2, 0);
console.log(starter, mainCourse);

// an array with an array

// nested destructuring

const nested = [2, 4, [5, 6]];
const [i, , j] = nested;
console.log(i, j);

// destructuring inside destructuring

const [a, , [b, c]] = nested;
console.log(a, b, c);

// variables will have default values if the array don’t have the exact or is smaller size than the destructuring part where new variables are

const [p, q, r] = [8, 9]; // let’s say we don’t know the size of the array
console.log(p, q, r);

// r will be undefined

const [p = 1, q = 1, r = 1] = [8, 9];

// r will now be 1

console.log(p, q, r);
const [p = 1, q = 1, r = 1] = [8];

// q will also become 1

console.log(p, q, r);
```