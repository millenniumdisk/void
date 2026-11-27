when body element is clicked, header turns blue from red
```js
// IIFE
(function() {
	const header = document.querySelector('h1');
	header.style.color = 'red';

	document.querySelector('body').addEventListener('click', function() {
		header.style.color = 'blue';
	})
})();
// the function beside 'click' is a callback function and got access to header because of closure
```