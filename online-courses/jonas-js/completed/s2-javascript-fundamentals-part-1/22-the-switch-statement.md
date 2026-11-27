switch is for equality and not for comparing stuff

code 1
```javascript
const day = "monday";

switch(day) {
case "monday": // strict equality day === "monday"
console.log("Plan course structure");
console.log("Go to coding meetup");
break;
case "tuesday":
console.log("Prepare theory videos");
break;
case "wednesday": // wed and thu got the same block to execute
case "thursday":
console.log("Write code examples");
break;
case "friday":
console.log("Record videos");
break;
case "saturday":
case "sunday":
console.log("Enjoy the weekend");
break;
default:
console.log("Not a valid day!");
}
```

```javascript
if(day === "monday") {
console.log("Plan course structure");
console.log("Go to coding meetup");
} else if(day ===  "tuesday") {
console.log("Prepare theory videos");
} else if(day === "wednesday" || day === "thursday") {
console.log("Write code examples");
} else if(day === "firday") {
console.log("Record videos");
} else if(day === "saturday" || day === "sunday") {
console.log("Enjoy the weekend");
} else {
console.log("Not a valid day!");
}
```
