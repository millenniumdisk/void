get username by getting the first letter of each word in the full name

```js
'use strict';

/////////////////////////////////////////////////
/////////////////////////////////////////////////
// BANKIST APP

// Data
const account1 = {
  owner: 'Jonas Schmedtmann',
  movements: [200, 450, -400, 3000, -650, -130, 70, 1300],
  interestRate: 1.2, // %
  pin: 1111,
};

const account2 = {
  owner: 'Jessica Davis',
  movements: [5000, 3400, -150, -790, -3210, -1000, 8500, -30],
  interestRate: 1.5,
  pin: 2222,
};

const account3 = {
  owner: 'Steven Thomas Williams',
  movements: [200, -200, 340, -300, -20, 50, 400, -460],
  interestRate: 0.7,
  pin: 3333,
};

const account4 = {
  owner: 'Sarah Smith',
  movements: [430, 1000, 700, 50, 90],
  interestRate: 1,
  pin: 4444,
};

const accounts = [account1, account2, account3, account4];

// Elements
const labelWelcome = document.querySelector('.welcome');
const labelDate = document.querySelector('.date');
const labelBalance = document.querySelector('.balance__value');
const labelSumIn = document.querySelector('.summary__value--in');
const labelSumOut = document.querySelector('.summary__value--out');
const labelSumInterest = document.querySelector('.summary__value--interest');
const labelTimer = document.querySelector('.timer');

const containerApp = document.querySelector('.app');
const containerMovements = document.querySelector('.movements');

const btnLogin = document.querySelector('.login__btn');
const btnTransfer = document.querySelector('.form__btn--transfer');
const btnLoan = document.querySelector('.form__btn--loan');
const btnClose = document.querySelector('.form__btn--close');
const btnSort = document.querySelector('.btn--sort');

const inputLoginUsername = document.querySelector('.login__input--user');
const inputLoginPin = document.querySelector('.login__input--pin');
const inputTransferTo = document.querySelector('.form__input--to');
const inputTransferAmount = document.querySelector('.form__input--amount');
const inputLoanAmount = document.querySelector('.form__input--loan-amount');
const inputCloseUsername = document.querySelector('.form__input--user');
const inputClosePin = document.querySelector('.form__input--pin');

// make the function receive the data named movements it will work on (we won't give it a global variable to work on)
// function should receive one array of movements and work on that data
// don't make the function work on a global variable but pass the data instead
const displayMovements = function(movements) {
	// innerHTML is similar to text content
	// text content simply returns the text itself
	// while innerHTML returns everything including the html code so all html tags will be included
	containerMovements.innerHTML = ""; // reset contents of container

	movements.forEach(function(mov, i) {
		// class name will change depedning on output of ternary operator
		const type = mov > 0 ? "deposit" : "withdrawal";

		const html = `
			<div class="movements__row">
			<div class="movements__type movements__type--${type}">${i + 1}: ${type}</div>
			<div class="movements__value">${mov}</div> 
			</div>
		`;

		containerMovements.insertAdjacentHTML("afterbegin", html);
		// containerMovements.insertAdjacentHTML("afterbegin", html); // inverted
		

	});
}
// data is from account1
displayMovements(account1.movements);

// console.log(containerMovements.innerHTML); // see html

/////////////////////////////////////////////////
/////////////////////////////////////////////////
// LECTURES

const currencies = new Map([
  ['USD', 'United States dollar'],
  ['EUR', 'Euro'],
  ['GBP', 'Pound sterling'],
]);

const movements = [200, 450, -400, 3000, -650, -130, 70, 1300];

/////////////////////////////////////////////////

// const user = "Steven Thomas Williams"; // stw
// const username = user.toLowerCase().split(" ").map(function(name) {
// 	return name[0]; // map is looping over the items in the array to get the first letter of each item then use join
// }).join("");

// const createUsernames = function(user) {
// 	// map is looping over the items in the array to get the first letter of each item then use join
// 	const username = user.toLowerCase().split(" ").map(name => name[0]).join("");
// 	return username;
// };

// function with side effect, we're changing the accounts in the array
const createUsernames = function(accs) {
	// we use forEach because we don't want a new array from a different method to loop over the array, forEach won't create a new array
	// map is looping over the items in the array to get the first letter of each item then use join

	accs.forEach(function(acc) {
		// create a new property for each account
		// acc.owner is a string which is the name
		acc.username = acc.owner
		.toLowerCase()
		.split(" ")
		.map(name => name[0])
		.join("");
	});
	
};

// console.log(createUsernames("Steven Thomas Williams"));

createUsernames(accounts);
```