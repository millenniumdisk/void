# 48-refactoring-our-code-the-dry-principle

```javascript
let secretNumber = Math.trunc(Math.random() * 20) + 1;
let score = 20;
let highscore = 0;

const displayMessage = function(message) {
	document.querySelector(”.message”).textContent = message;
}

document.querySelector(”.check”).addEventListener(”click”, function () {
	const guess = document.querySelector(”.guess”).value;
	
	if(!guess) {
		displayMessage("No number!");
	} else if(guess == secretNumber) {
		displayMessage("Correct Number!");
		document.querySelector(".number").textContent = secretNumber;
		// inline styles applied to html directly so it don't change the css file
		// two word names in css will be camel case in js
		document.querySelector("body").style.backgroundColor = "#60b347"; // need to be string
		document.querySelector(".number").style.width = "30rem";
		
	} else if(guess !== secretNumber) {
		if(score > 1) {
			displayMessage(guess > secretNumber ? "Too high!" : "Too low!");
			document.querySelector(”.message”).textContent = guess > secretNumber ? "Too high!" : "Too low!";
			score--;
			document.querySelector(”.score”).textContent = score;
		} else {
			displayMessage("You lost the game!");
		}
	}
};
document.querySelector(”.again”).addEventListener(”click”, function () {
	if(score > highscore) {
		highscore = score;
		document.querySelector(”.highscore”).textContent = highscore;
	}

	score = 20;
	secretNumber = Math.trunc(Math.random() * 20) + 1;
	displayMessage("Start guessing...");
	document.querySelector(".number").textContent = "?";
	document.querySelector(”.score”).textContent = score;
	document.querySelector(”.guess”).value = "";
	document.querySelector(".number").style.width = "15rem";
	document.querySelector("body").style.backgroundColor = "#222";
});
```