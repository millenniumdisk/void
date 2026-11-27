```js
// array of arrays
// one array is one entry of map with key and value
const currencies = new Map([
  ['USD', 'United States dollar'],
  ['EUR', 'Euro'],
  ['GBP', 'Pound sterling'],
]);
// we can call for each on a map
// the callback function also has 3 parameters
// curren value, key and map that is  being looped over
currencies.forEach(function(value, key, map) {
	console.log(`${key}: ${value}`);
});
// set
// we need to pass an interable to Set()
// pass an arrray
// key is the same as value
// set don't have keys and don't have index
// we can write _ which is a throwaway variable or a variable that is not neccessary which is just a convention to avoid confusion because key is not needed
const currenciesUnique = new Set(["USD", "GBP", "USD", "EUR", "EUR"]);
currenciesUnique.forEach(function(value, key, map) {
	console.log(`${key}: ${value}`);
});

const currenciesUnique = new Set(["USD", "GBP", "USD", "EUR", "EUR"]);
currenciesUnique.forEach(function(value, _, map) {
	console.log(`${value}: ${value}`); // only use one value variable because this is a set is ok
});
```