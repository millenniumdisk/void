closure is not a feature that we explicitly use
we don't create closures manually
closure happens automatically in certain situations

```js
// return a new function
const secureBooking = function () {
	let passengerCount = 0; // can't be changed or accessed outside the function

	return function() {
		passengerCount++; // update
		console.log(`${passengerCount}`);
	}
}

const booker = secureBooking(); // function call and booker becomes a function
booker();
booker();
booker();

// .dir is just a check
console.dir(booker); // we can see closure
// the variable environment with passengerCount is in the heap after the function completed its execution
// booker is a function in the global scope but the environment where it was created was gone which is the secureBooking
// but passengerCount can still be accessed
// a closure makes a function remember all the variables that existed at the function's birthplace
// secureBooking is the birthplace of booker function
// the function remembers everything at its birthplace by the time it was created
// if an object is reachable by a closure, it can't be garbage collected and will stay in the heap indefinitely
// this applies to objects in the heap and variable environments for variables that are stored in the stack
// any function always has access to the variable environment of the execution context in which the function was created
// booker was born in secureBooking
// scope chain is preserved because of the closure
// booker closed over its parent scope or over its parent variable environment including function arguments which will stay with booker forever even after the execution context is gone
// closure - a function won't lose connection to variables that existed at the function's birthplace
// closure is like a backpack that a function carries and the backpack contains all the variables that were present in the environment where the function was created
// we don't have to create closures manually because javascript will do it automatically
// we can't explicitly access closed over variables because closure is just an internal property of a function
```