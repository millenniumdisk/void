```js

const breeds = [
  {
    breed: 'German Shepherd',
    averageWeight: 32,
    activities: ['fetch', 'swimming'],
  },
  {
    breed: 'Dalmatian',
    averageWeight: 24,
    activities: ['running', 'fetch', 'agility'],
  },
  {
    breed: 'Labrador',
    averageWeight: 28,
    activities: ['swimming', 'fetch'],
  },
  {
    breed: 'Beagle',
    averageWeight: 12,
    activities: ['digging', 'fetch'],
  },
  {
    breed: 'Husky',
    averageWeight: 26,
    activities: ['running', 'agility', 'swimming'],
  },
  {
    breed: 'Bulldog',
    averageWeight: 36,
    activities: ['sleeping'],
  },
  {
    breed: 'Poodle',
    averageWeight: 18,
    activities: ['agility', 'fetch'],
  },
];

// 1
//const huskyWeight = breeds.filter(dog => dog.breed === "Husky").averageWeight;
const huskyWeight = breeds.filter(breed => breed.breed === "Husky").averageWeight;
console.log(huskyWeight);

// 2
const dogsBothActivities = breeds
	.find(breed => breed.activities.includes("running") && breed
	.activities.includes("fetch")).breed;
console.log(dogsBothActivities);

// 3
// const allActivities = breeds.map(dog => dog.activities).flat();
const allActivities = breeds.flatMap(breed => breed.activities);
console.log(allActivities);

// 4
// convert set to array with [...]
const uniqueActivities = [...new Set(allActivities);

// 5
const swimmingAdjacent = [...new Set(
	breeds
		.filter(breed => breed.activities.includes("swimming"))
		.flatMap(breed => breed.activities)
		.filter(activity => activity !== "swimming")
	)
];

// 6
console.log(breeds.every(dog => dog.averageWeight >= 10));

// 7
console.log(breeds.some(dog => dog.activities.length >= 3));

// bonus
// includes() returns a boolean value
// Math.max() need numbers as many arguments but it can't take an array as argument
const result = Math.max(...breeds.filter(breed => breed.activities.includes("fetch")).map(breed => breed.averageWeight));
```