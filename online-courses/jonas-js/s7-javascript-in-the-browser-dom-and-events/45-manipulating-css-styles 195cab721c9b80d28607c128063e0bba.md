# 45-manipulating-css-styles

```javascript
const secretNumber = Math.trunc(Math.random() * 20) + 1;
let score = 20;
document.querySelector(".number").textContent = number;

document.querySelector(”.check”).addEventListener(”click”, function () {
	const guess = document.querySelector(”.guess”).value;
	
	if(!guess) {
		document.querySelector(”.message”).textContent = No number!; // no input
	} else if(guess == secretNumber) {
		document.querySelector(”.message”).textContent = "Correct Number!"; // player wins
		// inline styles applied to html directly so it don't change the css file
		// two word names in css will be camel case in js
		document.querySelector("body").style.backgroundColor = "#60b347"; // need to be string
		document.querySelector(".number").style.width = "30rem";
	} else if(guess > secretNumber) {
		if(score > 1) {
			document.querySelector(”.message”).textContent = Too high!;
			score--;
			document.querySelector(”.score”).textContent = score;
		} else {
			document.querySelector(”.message”).textContent = "You lost the game!";
		}
		
	} else if(guess < secretNumber) {
		if(score > 1) {
			document.querySelector(”.message”).textContent = Too low!;
			score--;
			document.querySelector(”.score”).textContent = score;
		} else {
			document.querySelector(”.message”).textContent = "You lost the game!";
		}
	}
};
```