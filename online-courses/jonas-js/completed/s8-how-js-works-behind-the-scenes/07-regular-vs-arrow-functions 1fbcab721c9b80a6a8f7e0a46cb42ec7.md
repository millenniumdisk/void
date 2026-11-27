# 07-regular-vs-arrow-functions

if function is inside an object, the this keyword will be undefined so we can use

const self = this;

before the function definition because this is not yet undefined

or another way is to use arrow function because arrow functions don’t have their own this keyword

we can use the `arguments` keyword to use like a list that contains all items that are the passed arguments in a function call if there are more than the number of parameters defined in the function definition or declaration