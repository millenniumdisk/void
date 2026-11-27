code1

const friends = [”Michael”,  “Steven”, “Peter”]

// push() returns length of new array

const newLength = friends.push(”Jay”); 

console.log(friends);

console.log(newLength);

// add to start of array

friends.unshift(”John”);

console.log(friends);

// removes last element

friends.pop(); // returns the removed element

const popped = friends.pop();

console.log(popped);

console.log(friends);

friends.shift(); // remove first element

console.log(friends);

// returns 1 if item is found in array

console.log(friends.indexOf(”Steven”)); 

// returns 0 if item is not found in array

console.log(friends.indexOf(”Bob”);

// returns true if item is found in array by using strict equality for the check so it don’t implement type coercion

console.log(friends.includes(”Steven”)); 

// returns false if item is not found in array

console.log(friends.includes(”Bob”);

friends.push(23); // number data type

console.log(friends.includes(”23”); // string

console.log(friends.includes(23);

if(friends.includes(”Peter”)) {

console.log(”You have a friend called Peter”);

}

if(friends.includes(”Steven”)) {

console.log(”You have a friend called Steven”);

}