```js

// split a string into multiple parts
// get a new array
// get each item without + to get 4 items
console.log("a+very+nice+string".split("+"));
// get 2 items
console.log("Jonas Schmedtmann".split(" "));

// we could use slice method but that is more complicated and in longer sentences almost impossible
const [firstName, lastName] = "Jonas Schmedtmann".split(" ");

// we could use a template literal but we will use join method
const newName = ["Mr.", firstName, lastname.toUpperCase()].join(' ');
// const newName = ["Mr.", firstName, lastname.toUpperCase()].join('-----');
console.log(newName);

// capitalize
const capitalizeName = function(name) {
	const names = name.split(" ");
	const namesUpper = [];

	for(const n of names) {
		// first letter is uppercase and add the rest of the letter starting from second letter to last
		// namesUpper.push(n[0].toUpperCase() + n.slice(1));
		namesUpper.push(n.replace(n[0], n[0].toUpperCase())); // give the string but change first letter to an uppercase
	}
	console.log(namesUpper.join(" "));
}

capitalizeName("jessica ann smith davis");
capitalizeName("jonas schmedtmann");

// padding
const message = "Go to gate 23!";
console.log(message.padStart(20, "+").padEnd(30, "+")); // 20 is length including the character added
console.log("Jonas".padStart(20, "+").padEnd(30, "+")); // more character will be added because string is shorter
// add at the end the additional characters with padEnd

// hide numbers
const maskCreditCard = function(number) {
	// convert number to string
	const str = number + "";
	const last = str.slice(-4);
	return last.padStart(str.length, "*"); // only show 4 characters but same length of string with * added
}
console.log(maskCreditCard(12368459));
console.log(maskCreditCard(43248879428361));
console.log(maskCreditCard("1023710293810298301"));

// repeat
const message2 = "Bad weather... All Departures Delayed... ";
console.log(message2.repeat(5)); // output is one big string

const planesInLine = function(n) {
	console.log(`There are ${n} planes in line ${"emoji".repeat(n)}`);
}
planesInLine(5);
planesInLine(3);
planesInLine(12);
```