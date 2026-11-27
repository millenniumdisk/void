# 14-equality-operators-double-equal-vs-triple-equal

14-equality-operators-double-equal-vs-triple-equal

# strict equality operator - it is strict because it does not perform type coercion

will return true if both are exactly the same

code 1

const age = 18;
if(age === 18)
console.log("You just became an adult");

# loose equality operator - does type coercion

code 2

const age = 18;
if(age == 18)
console.log("You just became an adult");

code 3

const age = "18";
if(age == 18)
console.log("You just became an adult");

avoid loose equality operator as a general rule for clean code

always use strict equality operator

we can use prompt function

code 4

const favourite = prompt("What's your favourite number?");
console.log(favourite); // string output

if(favourite == 23) {
console.log("Cool! 23 is an amazing number!");
}

code 5

const favourite = Number(prompt("What's your favourite number?"));
console.log(favourite); // string output

if(favourite === 23) {
console.log("Cool! 23 is an amazing number!");
} else if(favourite === 7) {
console.log("7 is also a cool number");
} else if(favourite === 9) {
console.log("9 is also a cool number");
} else {
console.log("Number is not 23 or 7 or 9");
}

code 6

// != is loose
// !== is strict

const favourite = Number(prompt("What's your favourite number?"));
console.log(favourite); // string output

if(favourite !== 23)
console.log("Why not 23?");