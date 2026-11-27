map method will give us a new array

the new array will contain in each position the results of applying a callback function to the original array elements

```js
// convert each item in array to us dollars
// items in array are euros
// one euro is 1.1 us dollars

const eurToUsd = 1.1;

const movements = [200, 450, -400, 3000, -650, -130, 70, 1300];

// we need a callback function just like in forEach
// we need to return the value that we want the new array to have in the current position
// the map function will return a new array so we store that array in movementsUSD
// using callbacks function is functional programming and is the new modern way in javascript
const movementsUSD = movements.map(function(mov) {
	return mov * eurToUsd;
	// return 23; // all items will have the same value
});

console.log(movements);
console.log(movementsUSD);
// the original array is not changed or mutated

// for of loop

const movementsUSDfor = [];
for (const mov of movements)
	movementsUSDfor.push(mov * eurToUsd);

console.log(movementsUSDfor);

// arrow function
const movementsUSD = movements.map(mov => mov * eurToUsd);

// return string and put it in the array as element

const movementsDescriptions = movements.map((mov, i) =>
	return `Movement ${i + 1}: You ${mov > 0 ? "deposited" : "withdrew"} ${Math.abs(mov)}`;
	
	// if (mov > 0)
	// 	return `Movement ${i + 1}: You deposited ${mov}`;
	// else
	// 	return `Movemt ${i + 1}: You withdrew ${Math.abs(mov)}`;
);
console.log(movementsDescriptions);
// we can access current item, index and array just like in forEach for map method
// in forEach, we printed console.log each item and it is a side effect but there is no side effect in map method because we returned string as item in array instead of using console.log

```