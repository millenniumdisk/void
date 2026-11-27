```js
"use strict";

dogsJulia = [5, 2, 4, 1, 15, 8, 3];
dogsKate = [16, 6, 10, 5, 6, 1, 4];

const calcAverageHumanAge = function(ages) {
	const convertedAges = ages.map(age => {
		if (age <= 2)
			return 2 * age;
		else
			return 16 + (age * 4);
	});

	const adultDogs = convertedAges.filter(age => age >= 18);
	const aveAge = adultDogs.reduce((acc, age) => acc + age, 0) / adultDogs.length;

	return aveAge;
};

calcAverageHumanAge(dogsKate);
calcAverageHumanAge(dogsJulia);
```

```js
dogsJulia = [5, 2, 4, 1, 15, 8, 3];
dogsKate = [16, 6, 10, 5, 6, 1, 4];

const calcAverageHumanAge = function(ages) {
	const humanAges = ages.map(age => (age <= 2 ? 2 * age : 16 + (age * 4)));
	const adults = humanAges.filter(age => age >= 18);
	console.log(humanAges);
	console.log(adults);
	
	// const average = adults.reduce((acc, age) => acc + age, 0) / adults.length;
	// adults.length can be used instead of arr.length
	const average = adults.reduce((acc, age, i, arr) => acc + age / arr.length, 0);

	return average;
};

const avg1 = calcAverageHumanAge(dogsJulia);
const avg2 = calcAverageHumanAge(dogsKate);
console.log(avg1, avg2);

// average can be calculated differently
// ave of 2 and 3
// (2+3) / 2
// 2.5
// ver2
// 2/2 + 3/2
// 2.5
```