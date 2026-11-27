```js
const flight = "LH234";
const jonas = {
	name: "Jonas Schmedtmann",
	passport: "23123871091273"
}

// you shouldn't change the values of parameters of a function
const checkIn = function(flightNum, passenger) {
	flightNum = "LH999";
	passenger.name = "Mr. " + passenger.name;

	// let's say number is compared to num in database
	if(passenger.passport === 23123871091273) {
		alert("Checked in");
	} else {
		alert("Wrong passport!");
	}
}

// checkIn(flight, jonas);
// console.log(flight);
// console.log(jonas);

// const flightNum = flight;
// const passenger = jonas;
// flight is just a primitive type, it is just a string, when it is passed, it is just copied to the function
// jonas is a reference type it is an object so a reference points to the object in the heap
// a reference is used by the function so it can modify the same object



// we passed an object so it will get modified
const newPassport = function(person) {
	// generate long num
	person.passport = Math.trunc(Math.random() * 100000000);
}

newPassport(jonas);
// won't be checked in
checkIn(flight, jonas);

// javascript doesn't have passing by reference, only passing by value
// we passed a value which is an address or a memory address
// we pass a reference but we do not pass by reference
```