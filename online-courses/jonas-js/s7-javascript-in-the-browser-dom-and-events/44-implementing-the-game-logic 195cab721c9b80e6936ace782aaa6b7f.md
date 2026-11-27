# 44-implementing-the-game-logic

```javascript
const secretNumber = Math.trunc(Math.random() * 20) + 1; // 1 to 20
// we need our score data in our js code and not only stored in dom
let score = 20;
document.querySelector(".number").textContent = number;

document.querySelector(”.check”).addEventListener(”click”, function () {
	const guess = document.querySelector(”.guess”).value;
	
	if(!guess) {
		document.querySelector(”.message”).textContent = No number!;
	} else if(guess == secretNumber) {
		document.querySelector(”.message”).textContent = "Correct Number!";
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