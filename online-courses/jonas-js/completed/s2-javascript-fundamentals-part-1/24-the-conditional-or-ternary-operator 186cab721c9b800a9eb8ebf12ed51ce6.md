conditional statement is similar to if else statement but in one line

const age = 23;

const drink = age >= 18 ? "wine" : "water"; // ?: is conditional or ternary operator
console.log(drink); // output is wine

let drink2;
if(age >= 18) {
drink2 = "wine";
} else {
drink2 = "water";
}

console.log(drink2);

console.log(`I like to drink ${"age >= 18 ? "wine" : "water"`);