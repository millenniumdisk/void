windows shortcut for emoji
windows icon + .

control structure

code 1

const age = 19;
const isOldEnough = age >= 18;

if(isOldEnough) {
console.log("Sarah can start driving license 🚗");
}

code 2

const age = 15;

if(age >= 18) {
console.log("Sarah can start driving license 🚗");
} else {
const yearsLeft = 18 - age;
console.log(`Sarah is too young. Wait another ${yearsLeft} years.`);
}

code 3

const birthYear = 1991;

if(birthYear <= 2000) {
let century = 20;
} else {
let century = 21;
}

console.log(century)

// error because we need to declare century variable outside of if and else block

code 3

const birthYear = 1991;
let century;

if(birthYear <= 2000) {
century = 20;
} else {
century = 21;
}

console.log(century)