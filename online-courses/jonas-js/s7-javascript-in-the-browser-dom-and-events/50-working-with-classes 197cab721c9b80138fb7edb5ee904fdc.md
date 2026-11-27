# 50-working-with-classes

remove the hidden class in html to make the modal visible

we can add class and check if an element contains a class

overlay also got hidden class

remove it

a class aggregates many styles that’s why this is how we add and remove styles to elements

export the styles into a class

display none is not visible

display block is visible

click the outside area of popup window to close the popup window

key press event

check if a class is present in an element

```
modal.style.display = "block";//one properties or style modification only
```

```javascript
"use strict";

const modal = document.querySelector(".modal");
const overlay = document.querySelector(".overlay");
const btnCloseModal = document.querySelector(".close-modal");
const btnsOpenModal = document.querySelectorAll(".show-modal");

const openModal = function() {//anonymouse function
		console.log("Button is clicked");
		//.hidden is error, use . for selector
		modal.classList.remove("hidden");//we can specify more classes to remove by adding remove and value inside ""
		overlay.classList.remove("hidden");
	}
const closeModal = function() {
	modal.classList.add("hidden");
	overlay.classList.add("hidden");
}

for(let i = 0; i < btnsOpenModal.length; i++)
	btnsOpenModal[i].addEventListener('click', openModal);

btnCloseModal.addEventListener("click", closeModal)
overlay.addEventListener("click", closeModal)
```