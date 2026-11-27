```js
'use strict';
const poll = {
	question: "What is your favourite programming language?",
	options: ["0: JavaScript", "1: Python", "2: Rust", "3: C++"],
	answers: new Array(4).fill(0),
	registerNewAnswer() {
		// get answer
		const answer = Number(prompt(`${this.question}\n${this.options.join('\n')}\n(Write option number)`));
		// should be less than the size of array
		console.log(answer);
		typeof answer === "number" && answer <this.answers.length() && this.answers[answer]++;

		//console.log(this.answers)
		this.displayResults();
		this.displayResults("string");
	},
	displayResults(type = 'array') {
		if(type === 'array') {
			console.log(this.answer);
		} else if (type === 'string') {
			// Poll results are 13, 2, 4, 1
			console.log(`Poll results are ${this.answers.join(', ')}`)
		}
	}
};
// poll.registerNewAnswer();

// calling the function will be an error because the this keyword is the button which is the one calling the function
// document.querySelector('.poll').addEventListener('click', poll.registerNewAnswer);

// this keyword will now point to poll object
document.querySelector('.poll').addEventListener('click', poll.registerNewAnswer.bind(poll));

// we want to call the method outside, not with the array inside the object with this keyword so we use call method
// what should the this keyword be like?
// we need an object which contains the answers property so there is no way for the method inside to call this.answers
// create new object
poll.displayResults.call({answers: [5, 2, 3]}, "string");
// [5, 2, 3]
// [1, 5, 3, 9, 6, 1]

// task 1
const poll = {
	question: "What is your favourite programming language?",
	options: ["0: JavaScript", "1: Python", "2: Rust", "3: C++"],
	answers: new Array(4).fill(0),

	registerNewAnswer() {
		let userInput = Number(prompt(`${this.question}\n${this.options[0]}\n${this.options[1]}\n${this.options[2]}\n${this.options[3]}\n(Write option number)`));

		// guard clause or inverse if statement
		if (typeof userInput != "number" || (userInput < 0 || userInput > 3)) {
			console.log("Error. Enter a valid choice.");
			return;
		}
			answers[userInput]++;
			this.displayResults(answers);
	},

	displayResults(type) {
		if (typeof type === "object") {
			console.log(type);
		} else if (typeof type === "string") {
			console.log(`Poll results are ${type}`);
		}
	}
};

document.querySelector('.anwer').addEventListener('click', poll.registerNewAnswer.bind(lufthansa));

```