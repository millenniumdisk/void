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


// console.log(containerMovements.innerHTML); // see html

// any array of movements can be received by function
// change argument from movements to acc to save data calculated and then displayed only before
const calcDisplayBalance = function(acc) {
	// calculate the balance
	// const balance = acc.movements.reduce((acc, mov) => acc + mov, 0);
	// acc.balance = balance; // create new property

	// save calculated value to the newly created property right away
	acc.balance = acc.movements.reduce((acc, mov) => acc + mov, 0);
	// update html
	labelBalance.textContent = `${acc.balance} EUR`; // use euro sign or EUR instead

	// accounts are still the same array referenced inside the functions, they are not passed by value so the new properties can be saved in the array of accounts, it points to the original object in the memory heap
	// it is not a copy of the original object
	// they just have different names
};

// change function to take the whole account to get interest variable
const calcDisplaySummary = function(acc) {
	const incomes = acc.movements.filter(mov => mov > 0)
		.reduce((acc, mov) => acc + mov, 0);
	labelSumIn.textContent = `${incomes} EUR`;

	const out = acc.movements.filter(mov => mov < 0)
		.reduce((acc, mov) => acc + mov, 0);
	labelSumOut.textContent = `${Math.abs(out)} EUR`;

	const interest = acc.movements.filter(mov => mov > 0)
		.map(deposit => deposit * acc.interestRate/100) // interest only applies if interest is 1 or higher
		.filter((int, i, arr) => {
			console.log(arr);
			return int >= 1;
		})
		.reduce((acc, int) => acc + int, 0);
	labelSumInterest.textContent = `${interest} EUR`;
};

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

const updateUI = function(acc) {
	displayMovements(acc.movements);
	calcDisplayBalance(acc);
	calcDisplaySummary(acc); // needs the whole account and not the movements only as argument
};

// EVENT HANDLERS (EVENT LISTENERS)
// put a callback function to addEventListener() after the first argument
// clicking the button will refresh the page because that is the default behavior of the button in a form element
// in html, submit button = reload page
// we stop that behavior by giving the function the event parameter called e for event
// btnLogin.addEventListener("click", function() {
// 	console.log("LOGIN");
// });

// we need the account in other places so variable is outside of the function
let currentAccount;

// pressing enter will also trigger the click event so enter key is like clicking the button
btnLogin.addEventListener("click", function(e) {
	e.preventDefault(); // prevent the form from submitting
	// console.log("LOGIN");

	// get value property to get the value of input field
	// we will get the object in the array
	currentAccount = accounts.find(acc => acc.username === inputLoginUsername.value)
	console.log(currentAccount);

	// need to convert string to number
	// if(currentAccount.pin === Number(inputLoginPin.value))
	// 	console.log("LOGIN");

	// if we enter a different account and no pin, it will be an error so we add && to check if currentAccount exists and checks the other condition so both must be true
	// if(currentAccount && currentAccount.pin === Number(inputLoginPin.value))
	// 	console.log("LOGIN");

	// optional chaining
	// pin property will only be read if currentAccount exists
	if(currentAccount?.pin === Number(inputLoginPin.value)) {
		// get the first element of the array from split()
		labelWelcome.textContent = `Welcome back ${currentAccount.owner.split(" ")[0]}`/

		// containerApp contains .app style in css
		// 100 works but 1 is the value for default opacity and 0 is hidden
		// opacity is between 0 to 1 value
		// it is good to use classes for this changing of styles
		containerApp.computedStyleMap.opacity = 1;
		// display movements, balance and summary should be removed from before because we don't want to call those functions when the script is loaded but only when we got the data that we want to display (we get the data when we login)

		// remove contents of login input fields
		inputLoginUsername.value = inputLoginPin.value = "";
		// make input login fields lose its focus
		inputLoginPin.blue();

		// remove the function calls and add them inside here
		// function needs a movements argument (hover on function in vscode)

		updateUI(currentAccount);
		
	}
});

// this is also a form so we need e and preventDefault()
btnTransfer.addEventListener("click", function(e) {
	e.preventDefault();

	const amount = Number(inputTransferAmount.value);
	const receiverAcc = accounts.find(acc => acc.username === inputTransferTo.value);
	console.log(amount, receiverAcc);

	// check if amount is positive to transfer and if user has enough money
	// we can't transfer money to our own account
	// check if receiver acc exists
	// if (amount > 0 && receiverAcc && currentAccount.balance >= amount & receiverAcc.username !== currentAccount.username)
	// we are only asking for receiverAcc?.username to be different to currentAccount.username
	// we need receiverACC && to check if account exists
	// clear input after transfer whether it is successful or not
	inputTransferAmount.value = inputTransferTo.value = "";
	if (amount > 0 && receiverAcc && currentAccount.balance >= amount & receiverAcc?.username !== currentAccount.username)
	{
		// console.log("Transfer valid");
		// doing the transfer
		currentAccount.movements.push(-amount);
		receiverAcc.movements.push(amount);

		updateUI(currentAccount);
	}
});

btnLoan.addEventListener("click", function(e) {
	e.preventDefault();
	const amount = Number(inputLoanAmount.value);

	// if(amount > 0 && currentAccount.movements.some(mov => mov >= amount / 10))
	
	if(amount > 0 && currentAccount.movements.some(mov => mov >= amount * 0.1)) {
		currentAccount.movements.push(amount);

		updateUI(currentAccount);
		// requesting a very high amount beyond the limit should prompt an error in a real world project (like 50,000)
	}
});

btnClose.addEventListener("click", funcion(e)){
	e.preventDefault();
	// console.log("Delete");
	

	// check if user and pin is correct
	// check if user exists
	// findIndex() will return the first index that matches the condition
	// findIndex() returns the index
	// indexOf(23) is different because it will only check if the value is in the array and give its index, in findIndex we can create a complex condition that returns true or false
	if (currentAccount.username === inputCloseUsername.value && Number(inputClosePin.value)) {
		const index = accounts.findIndex(acc => acc.username === inputCloseUsername.value && acc.pin === Number(inputClosePin.value));
	}
	// console.log(index);

	accounts.splice(index, 1); // splice mutates the underlying array so no need to save the changes because it is automatically changed
	containerApp.style.opacity = 0; // hide UI

	// clear input fields
	// should be after if statement so if statement can check the data in the input fields
	inputCloseUsername.value = inputClosePin.value = "";

	// find and findIndex got access to index and array just like the other array methods
};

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

// array insinde an array
// nested array
// one level of nesting
const arr = [[1, 2, 3], [4, 5, 6], 7, 8];
// default is 1 as argument on how deep to flatten
// array will contain elements in the same level
// remove nested array and take elements seperately into one array
// no callback function needed
console.log(arr.flat());

// deeper array
// array inside of array inside of array
// flat() only goes one level deep
const arrDeep = [[[1, 2], 3], [4, [5, 6]], 7, 8];
// array will still contain arrays inside
// there will still be inner arrays
// console.log(arrDeep.flat());
// console.log(arrDeep.flat(1));

// depth argument
// 2 levels deep
console.log(arrDeep.flat(2));

// get total of all movements in all accounts
// return the movements arrays inside each of the objects in the acc array
// const accountMovements = accounts.map(acc => acc.movements);
// console.log(accountMovements);
// const allMovements = accountMovements.flat();
// console.log(allMovements);
// const overallBalance = allMovements.reduce((acc, mov) => acc + mov, 0);
// console.log(overallBalance);

// chain methods
// const overallBalance = accounts.map(acc => acc.movements).flat().reduce((acc, mov) => acc + mov, 0);
// console.log(overallBalance);

// using a map first then flat next is common
// flatMap() only goes one level deep for flattening
// flatMap() is better for performance
// flatMap() needs callback function since it will also do mapping
// use flat() for deeper flattening
const overallBalance = accounts.flatMap(acc => acc.movements).reduce((acc, mov) => acc + mov, 0);