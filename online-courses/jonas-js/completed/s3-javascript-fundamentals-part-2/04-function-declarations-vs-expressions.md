function expressions should be declared first before it can be used

anonymous function = function without a name

code1

// expression

const calculateAge = function(birthyear) {

return 2040 - birthyear;

}

const age = calculateAge(1990);

console.log(age);