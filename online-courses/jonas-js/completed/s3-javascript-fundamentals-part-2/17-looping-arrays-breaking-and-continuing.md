# 36-looping-arrays-breaking-and-continuing

const jonasArray = [

“Jonas”,

“Schmedtmann”,

2037 - 1991,

“teacher”,

[”Michael”, ”Peter”, ”Steven”],

true

];

// array is an object

for(let i = 0; i < 5; i++) {

console.log(jonas[i]);

}

const types = [];

for(let i = 0; i < jonas.length; i++) {

console.log(jonas[i], typeof jonas[i]);

types.push(typeof jonas[i]);

}

console.log(types);

const years = [1991, 2007, 1969, 2020];

const ages = [];

for(let i = 0; i < years.length; i++) {

ages.push(2037 - years[i]);

}

console.log(ages);

for(let i = 0; i < years.length; i++) {

if(typeof jonas[i] !== “string”) continue;

console.log(jonas[i], typeof jonas[i]);

}

for(let i = 0; i < years.length; i++) {

if(typeof jonas[i] === “number”) break;

console.log(jonas[i], typeof jonas[i]);

}