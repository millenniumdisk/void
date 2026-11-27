```javascript
const hasDriversLicense = true;
const hasGoodVision = true;

console.log(hasDriversLicense && hasGoodVision);
console.log(hasDriversLicense || hasGoodVision);
console.log(!hasDriversLicense);

const isTired = false;

if(hasDriversLicense && hasGoodVision && !isTired) {
	console.log("Sarah is able to drive!");
} else {
	console.log("Someone else should drive...");
}
```