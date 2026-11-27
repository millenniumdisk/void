```js
dogsJulia = [5, 2, 4, 1, 15, 8, 3];
dogsKate = [16, 6, 10, 5, 6, 1, 4];

// we can't divide by adults.length because there is no adults variable and we can only use arr variable to get length in order to get average
const calcAverageHumanAge = ages => ages.map(age => (age <= 2 ? 2 * age : 16 + (age * 4)))
		.filter(age => age >= 18)
		.reduce((acc, age, i, arr) => acc + age / arr.length, 0);


const avg1 = calcAverageHumanAge(dogsJulia);
const avg2 = calcAverageHumanAge(dogsKate);
console.log(avg1, avg2);
```