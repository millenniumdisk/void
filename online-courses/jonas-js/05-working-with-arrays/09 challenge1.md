```js
"use strict";

const dogsJulia = [3, 5, 2, 12, 7];
const dogsKate = [4, 1, 15, 8, 3];

// const dogsJulia = [9, 16, 6, 8, 3];
// const dogsKate = [10, 5, 6, 1, 4];


const checkDogs = function(dogsJulia, dogsKate) {
	const newDogsJulia = dogsJulia.slice(1, 3);
	const newArr = [...newDogsJulia, ...dogsKate];

	newArr.forEach(function(item, i) {
		let string = item >= 3 ? `Dog number ${i} is an adult, and is ${item} years old` : `Dog number ${i} is still a puppy`;
		console.log(string);
	});
};

checkDogs(dogsJulia, dogsKate);
```

```js
"use strict";

const dogsJulia = [3, 5, 2, 12, 7];
const dogsKate = [4, 1, 15, 8, 3];

// const dogsJulia = [9, 16, 6, 8, 3];
// const dogsKate = [10, 5, 6, 1, 4];

const checkDogs = function(dogsJulia, dogsKate) {
	const dogsJuliaCorrected = dogsJulia.slice();
	dogsJuliaCorrected.splice(0, 1);
	dogsJuliaCorrected.splice(-2);
	// dogsJulia.slice(1, 3); // this is ok also instead
	const dogs = dogsJuliaCorrected.concat(dogsKate);

	dogs.forEach(function(dog, i) {
		if (dog >= 3) {
			console.log(`Dog number ${i + 1} is an adult, and is ${dog} years old`);
		} else {
			console.log(`Dog number ${i + 1} is still a puppy`);
		}
	});
};

checkDogs(dogsJulia, dogsKate);
```