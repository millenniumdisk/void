# 33-object-methods

code1

const jonas = {

firstName: “Jonas”, 

lastName: “Schmedtmann”,

birthYear:1991,

job: “teacher”,

friends: [”Michael”, ”Peter”, ”Steven”],

hasDriversLicense: true,

// we can only use function expression inside objects

// calcAge: function(birthYear) {

// return 2037 - birthYear;

//}

//calcAge: function() {

//console.log(this);

//return 2037 - this.birthYear; // don’t use jonas.birthYear because it is bad if object name changes

//}

calcAge: function() {

// create a new property with this.age

this.age = 2037 - this.birthYear;

return this.age;

}

getSumarry: function() {

return `${this.firstName) is a $(this.age)-year old ${this.job), and he has $(this.hasDriversLicence ? “a” : no”) driver’s license`;

}

};

//const calcAge = function(birthYear) {

// return 2037 - birthYear;

//}

//instead of putting age all the time, use age inside obj and don’t repeat code to follow dry principle

console.log(jonas.calcAge(1991));

console.log(jonas.[”calcAge”](1991));

console.log(jonas.calcAge());

console.log(jonas.age);

console.log(jonas.getSummary());