# 43-handling-click-events

code1

const x = function() {

console.log(23);

}

document.querySelector(”.check”).addEventListener(”click”, function () {

console.log(document.querySelector(”.guess”).value);

document.querySelector(”.message”).textContent = “Correct Number!”

};

code2

document.querySelector(”.check”).addEventListener(”click”, function () {

const guess = document.querySelector(”.guess”).value;

console.log(guess, typeof guess); // guess is a number not a string

if(!guess) {

document.querySelector(”.message”).textContent = No number!;

}

};