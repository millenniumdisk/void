const ageJonas = 2037 - 1991;
const ageSarah = 2037 - 2018;

code2
const now = 2037;
const ageJonas = now - 1991;
const ageSarah = now - 2018;
console.log(ageJonas, ageSarah);

console.log(ageJonas + 2, ageSarah / 10, 2 ** 3); // 2 ** 3 is 2 to the power of 3

const firstName = "Mochi";
const lastName = "Kitkat";
console.log(firstName + " " + lastName);

another better kind of concatenation of strings is template string

code3

let x = 10 + 5; // operator precedence makes + execute first before =
x += 4;
x++;
x--;
console.log(x);

console.log(ageJonas > ageSarah); // >, <, >=, <=
console.log(ageSarah >= 18);

const isFullAge = ageSarah >= 18; // store the value of result to use later
console.log(now - 1991 > now - 2018)