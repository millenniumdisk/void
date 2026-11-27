easy way to build strings using template literals

code 1

const firstName = "Jonas";
const job = "teacher";
const birthYear = 1991;
const year = 2037;

const jonas = "I'm " + firstName + ", a " + (year - birthYear) + " years old " + job + "!";
console.log(jonas)

type coercion

javascript will convert the number to a string so it can
concatenate them and join them with the rest of the strings

starting with ES6, template literals can be used

template literals - we can write strings in a more normal way and insert variables directly into the string
use back ticks `` and we can write any expression inside it

code 2

const jonasNew = `I'm ${firstName}, a ${year - birthYear} year old ${job}!`;

we can also use back ticks to all regular strings without any variables in it

code 3
console.log(`Just a regular string...`);

before it is hard to write multi line string in javascript like the code below

code 4

console.log('String with \n\
multiple \n\
lines');

now just press enter key to put multi lines

console.log(`String multiple lines`);