```js
document.body.append(document.createElement("textarea"));
document.body.append(document.createElement("button"));


// attach event handler to button
// there is textarea and button on webpage
// select button
document.querySelector("button").addEventListener("click", function() {
	const text = document.querySelector("textarea").value;
	// console.log(text); // value of text is a long string with variable names
	const rows = text.split("\n");
	for (const [i, row] of rows.entries()) {
		const [first, second] = row.toLowerCase().trim().split("_");
		const output = `${first}${second.replace(second[0], second[0].toUpperCase())}`;
		// even if space is not an argument, it will be added as pad
		console.log(`${output.padEnd(20, " ")}${"emoji".repeat(i)}`)
	}
});



const convert = function(longString) {
	let count = 1;
	const names = longString.split("\n");
	for(const name of names) {
		const trimmedName = name.trim();
		const arrayOfWords = trimmedName.split("_");
		const newArray = [];
		for(word of arrayOfWords) {
			const allLowerCase = word.toLowerCase();
			const newWord = allLowerCase[0].toUpperCase + allLowerCase.slice(1);
			newArray.push(newWord);
		}
		message = "*";
		console.log(newArray.join("") + message.repeat(count));
		count += 1;
	}
}
```