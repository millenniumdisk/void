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
			<div class="movements__value">${mov}EUR</div> 
			</div>
		`;

		containerMovements.insertAdjacentHTML("afterbegin", html);
		// containerMovements.insertAdjacentHTML("afterbegin", html); // inverted
		

	});
}
// data is from account1
displayMovements(account1.movements);

// console.log(containerMovements.innerHTML); // see html

// any array of movements can be received by function
const calcDisplayBalance = function(movements) {
	// calculate the balance
	const balance = movements.reduce((acc, mov) => acc + mov, 0);

	// update html
	labelBalance.textContent = `${balance} EUR`; // use euro sign or EUR instead
};
calcDisplayBalance(account1.movements);

const calcDisplaySummary = function(movements) {
	const incomes = movements.filter(mov => mov > 0)
		.reduce((acc, mov) => acc + mov, 0);
	labelSumIn.textContent = `${incomes} EUR`;

	const out = movements.filter(mov => mov < 0)
		.reduce((acc, mov) => acc + mov, 0);
	labelSumOut.textContent = `${Math.abs(out)} EUR`;

	const interest = movements.filter(mov => mov > 0)
		.map(deposit => deposit * 1.2/100) // interest only applies if interest is 1 or higher
		.filter((int, i, arr) => {
			console.log(arr);
			return int >= 1;
		})
		.reduce((acc, int) => acc + int, 0);
	labelSumInterest.textContent = `${interest} EUR`;
};
calcDisplaySummary(account1.movements);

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
createUsernames(accounts);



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

// we want to take all movement deposits and convert them to us dollars and add them all up
// instead of doing individually and using variables
// it can be done all in one go
// filter will return an array so we can call map on that array
// we can call more filters and maps after the .map() but we will use reduce
// we can't chain after reduce because it returns one value and not an array
const eurToUsd = 1.1;
const totalDepositsUSD = movements
	.filter(mov => mov > 0)
	.map(mov => mov * eurToUsd)
	.reduce((acc, mov) => acc + mov, 0);
console.log(totalDepositsUSD);

// use arr to see mistake
const totalDepositsUSD = movements
	.filter(mov => mov < 0)
	.map((mov, i, arr) => {
		console.log(arr);
		return mov * eurToUsd;
	})
	.reduce((acc, mov) => acc + mov, 0);
// we should not overuse chaining
// we should try to optimize it
// chaining lots of methods one after another can cause performance issues
// if we have really huge arrays
// if we have a huge chain of methods chained after one of another
// we should try to compress all the functionality that they do into
// as little methods as possible
// ex. we create more map methods than what is needed where we only need one
// it is bad practice to chain methods that mutate the original array like splice method
// don't chain splice or reverse method
```