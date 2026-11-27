```js
// + are deposits and - are withdrawals like in a bank
const movements = [200, 450, -400, 3000, -650, -130, 70, 1300];

// for of loop
for (const movement of movements) {
	if (movement > 0) {
		console.log(`You deposited ${movement}`);
	} else {
		console.log(`You withdrew ${Math.abs(movement)}`); //.abs will remove - sign
	}
}
// forEach loop might be easier than for of loop
// for each method needs a callback function
// for each is a higher order function that needs a callback function to tell it what to do
// it is the for each method that will call the callback function
// we are not calling it ourselves
// the for each method will loop over the array and it will execute the callback function in each iteration
// for each will pass the current element as argument to the callback function for each iteration we can specify it as movement
// we can name it any name instead of movement
movements.forEach(function(movement) {
	if (movement > 0) {
		console.log(`You deposited ${movement}`);
	} else {
		console.log(`You withdrew ${Math.abs(movement)}`); //.abs will remove - sign
	}
});
// for each method operation
// 0: function(200)
// 1: function(450)
// 2: function(400) ...
// we use a callback function to tell another high order function what it should do
// for of loop
for (const [i, movement] of movements.entries()) {
	if (movement > 0) {
		console.log(`Movement ${i + 1}: You deposited ${mov}`);
	} else {
		console.log(`Movement ${i + 1}: You withdrew ${Math.abs(mov)}`); //.abs will remove - sign
	}
}
// for each also passes the index and the entire array that we are looping
// we can specify them in our parameter list
// we can use 1 parameter, 2 parameters or 3
// the names don't matter but the order of parameters matter	
movements.forEach(function(mov, i, arr) {
	if (mov > 0) {
		console.log(`Movement ${i + 1}: You deposited ${movement}`);
	} else {
		console.log(`Movement ${i + 1}: You withdrew ${Math.abs(movement)}`); //.abs will remove - sign
	}
});
// you can't break out of a for each loop so continue and break don't work in for each loop
```