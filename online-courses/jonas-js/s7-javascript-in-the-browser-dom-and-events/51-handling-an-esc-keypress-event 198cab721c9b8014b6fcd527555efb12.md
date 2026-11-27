# 51-handling-an-esc-keypress-event

we can close the modal by click the close button and by clicking outside the modal

we need to add closing the modal by pressing esc key

respond to keyboard events

use add event listener

keyboard event is another type of event

keyboard events are global events because they don’t happen on one specific element

for keyboard events, we listen on the whole document

by using add event listener on the document, we are listening for events everywhere so no matter where they happen on the page, they will always trigger the event handler that we’re going to specify

three types of event for keyboard

key down - fired as soon as we press down the key

key press - fired continuously as we keep our finger on a key

key up - only happens when we lift our finger off the key

the information about which key was pressed will be stored in the event that is going to occur as soon as any key is pressed

if any key is hit, a key down event is generated and listener function or handler function is waiting for that event to happen

any time that an event like this occurs, javascript generate an object which contains all information about the event itself and we can access that object in the event handler function

```javascript
document.addEventListener('keydown', function() {

}) // function will happen for any keypress
```

```javascript
document.addEventListener('keydown', function(e) {
	console.log(e);
}) // event e is an object and is generated when an event happens and is passed as an argument
```

```javascript
document.addEventListener('keydown', function(e) {
	console.log(e.key);
}) // Escape is output if escape key is pressed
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

document.addEventListener('keydown', function(e) {
	if(e.key === "Escape" && !modal.classList.contains("hidden")) {
		closeModal(); // if no hidden class, close modal
	}
})
```