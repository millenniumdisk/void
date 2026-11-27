```js
'use strict';
// function that is only executed once
// it disappears right after it is called once
// execute a function immediately and not save it somewhere
// function expression
// trick javascript this is just an expression by enclosing the function with ()
// function value
// not called
(function() {
    console.log("Test.");
})
// call
(function() {
    console.log("Test.");
})();
// arrow function
(() => console.log("Test."))();
// all data defined inside a scope is private, it can only be accessd by the function where the variable is defined
// data is encapsulated, data is part of the function
// data privacy
// we need to protect variables from being accidentally overwritten by some other parts of the program or external scripts or libraries
// hide variables with scopes
{
    const isPrivate = 23;
    var notPrivate = 46; // can be accessed
}
// can't access
console.log(isPrivate);
```