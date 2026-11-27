```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Document</title>

	<link rel="stylesheet" href="main.css">
</head>
<body>
	<div class="box first-box">I'm a box!</div>
	<div class="box">I'm a box!</div>
</body>
</html>
```

border-box should be the value in box-sizing to make div have viewport height at 100%
make width less than 50% to 48% to make the two div be side by side
hiding the first box with display: none will make it be out of the document flow but be still in the dom while visibility: hidden will make the space still be occupied by first box but it is not seen

selecting last element can be done with class or id

using last-of-type is not effective so use it only from time to time and not overuse it

adding more the selector is inefficient
```css
html, body {
	height: 100%;
}

.box {
	border: 3px solid red;

	/* top right bottom left order */
	padding: 5px 10px 15px 20px;

	/* top right bottom left */
	margin: 10px 20px 30px 40px;

	/* height refers to container not to viewport
	so take 100% of parent's height */
	height: 300px;
	
	width: 48%;
	display: inline-block;
	box-sizing: border-box;
	margin: 0;
}

div:last-of-type:hover {
	border-color: green;
}
```