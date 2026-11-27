# 56-resetting-the-game

```js
'use strict';

const player0El = document.querySelector('.player--0');
const player1El = document.querySelector('.player--1');

// dom element

const score0El = document.querySelector("#score--0");

// another way of getting id which is a little faster and is only useful when selecting thousands of elements at once

const score1El = document.getElementById("score--1");
const current0El = document.getElementById("current--0");
const current1El = document.getElementById("current--1");

const diceEl = document.querySelector(".dice");

const btnNew = document.querySelector(".btn--new");
const btnRoll = document.querySelector(".btn--roll");
const btnHold = document.querySelector(".btn--hold");

// initial values

let scores, currentScore, activePlayer, playing;

// reset or new game or starting values
const init = function() {
scores = [0, 0]; // counter
currentScore = 0;
activePlayer = 0; // remember the one who'a playing
playing = true;

score0El.textContent = 0;
score1El.textContent = 0;
current0El.textContent = 0;
current1El.textContent = 0;

diceEl.classList.add("hidden");
player0El.classList.remove('player--winner');
player1El.classList.remove('player--winner');
player0El.classList.add('player--active');
player1El.classList.remove('player--active');
};
init();

const switchPlayer = function() {
	document.getElementById(`current--${activePlayer}`).textContent = 0;
	currentScore = 0;
	activePlayer = activePlayer === 0 ? 1 : 0;
	player0El.classList.toggle('player--active');
	player1El.classList.toggle('player--active');
};

// we add a hidden class in css and toggle that to dice to show and hide it;

// roling dice functionality

btnRoll.addEventListener("click", function() {
	if(playing) {
		const dice = Math.trunc(Math.random() * 6) + 1;
		diceEl.classList.remove("hidden");
		diceEl.src = `dice-${dice}.png`;
	
		// we should not store data in the dom or on the ui
		
		if(dice !== 1) {
			currentScore += dice;
			document.getElementById(`current--${activePlayer}`).textContent = currentScore;
		} else {
			switchPlayer();
		}
	}
});

btnHold.addEventListener('click', function() {
	if(playing) {
		// add current score to total score
		scores[activePlayer] += currentScore;
		document.getElementById(`score--${activePlayer}`).textContent = scores[activePlayer];
		
		// check if score is 100
		if(scores[activePlayer] >= 100) {
			// player has won
			// end game
			playing = false;
			diceEl.classList.add('hidden');
			document.querySelector(`.player--${activePlayer}`).classList.add('player--winner');
			document.querySelector(`.player--${activePlayer}`).classList.remove('player--active');
			
		} else {
			// switch player
			switchPlayer();
		}
	}
});

// reset or new game
btnNew.addEventListener('click', init);
```