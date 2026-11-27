we don't need to return a function to another function to create a closure

```js
let f;

const g = function() {
	const a = 23;

	f = function() {
		console.log(a * 2);
	}
}

g();
f();
// a is inside the backpack of the f funtion
```

```js
let f;

const g = function() {
	const a = 23;

	f = function() {
		console.log(a * 2);
	}
}

const h = function() {
	const b = 777;

	f = function() {
		console.log(b * 2);
	}
}

g();
f();
console.dir(f);
h(); // reassign f function
f(); // f function will only remember the new variable
console.dir(f);
```
when you reassign functions even without returning them will create closures

```js
// timer don't need to return a functiont o have a closure
const boardPassengers = function(n, wait) {
	const perGroup = n / 3;

	setTimeout(function() {
		console.log(`We are now boarding all ${n} passengers`);

		console.log(`There are 3 groups, each with ${perGroup} passengers`);
	}, wait * 1000);


	console.log(`Will start boarding in ${wait} seconds`);
}

const perGroup = 1000; // closure has priority over the scope chain so the variable 180 will be used instead of 1000
boardPassengers(180, 3); // 3 seconds
// setTimeout need to parameters, the first one is a function which will be executed and the function will be executed after a certain time, 1000 ms can be specified
// it is a callback function because it is called later after 1 sec
// closure also includes the arguments so even if boardPassengers function has finished executing, the setTimeout can still access the n and perGroup variables
```