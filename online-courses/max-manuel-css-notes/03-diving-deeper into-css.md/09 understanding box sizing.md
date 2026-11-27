the width will be dynamically calculated depending on the size of the window in browser because it is set to 100%

the height is fixed because it got a 528px value

default calculation is content box

the output will be shifted to right even if width is set to 100% after just adding padding, border and margin which is strange

width won't change when window of broser is changed because it is still 100%

by default, setting height will only be for content height

padding, border and margin are not added to the height when setting height

the width will also be smaller and not 100% of the browser window

padding, border and margin will be added to the width later

default behavior made the element be positioned incorrectly

all elements by default have a certain way of calculating width and height which is called content box

box sizing property

if we set width and height then added padding, border and margin, element will be positioned differently
we set width and height of content in an element by default

box-sizing default is content-box

we can add content box by adding box sizing property to the element we want to add it with

content box makes setting height and width be about setting width and height of content
```css
#product-overview {
	background: #ff1b68;
	width: 100%;
	height: 528px;
	padding: 10px;
	border: 5px solid black;
	margin: 10px;
	box-sizing: content-box;
}
```

change it to border-box which is common that we set it to overwrite style for all elements to always use border-box

setting height and width will be the height and width that includes padding and border but not margin

we can't make margin be included

the element is still not positioned correctly because margin is not included in calculation

border box is the setting you often want to use

it is common to set all elements to border box because it is easy to think of height and width that includeds padding and border unlike just content

border box is useful and very important which makes it usually used as default style for all elements

we can add border box to body but border box won't be inherited by section because it is a block level element and browser is setting its defaults so section is back to content box

we need to use universal selector to apply border box
```css
#product-overview {
	background: #ff1b68;
	width: 100%;
	height: 528px;
	padding: 10px;
	border: 5px solid black;
	margin: 10px;
	box-sizing: border-box;
}
```

remove margin to avoid box moving to right to make element sit on edge

border-box is used as default style for all elements

section is block element so border sets its own defaults even if we make body have border-box

we need to use universal selector. one rare case where it is used

to reset all elements to have a certain behavior

star or universal selector is not using inheritance

it is not the same as with body which uses inheritance

it is selecting every element which overwrites inheritance and browser defaults

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>uHost</title>
    <link rel="shortcut icon" href="favicon.png">
		
		<link rel="preconnect" href="https://fonts.googleapis.com">
		<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
		<link href="https://fonts.googleapis.com/css2?family=Anton&family=Montserrat:ital,wght@0,100..900;1,100..900&display=swap" rel="stylesheet">

		<link rel="stylesheet" href="main.css">
</head>

<body>
    <main>
        <section id="product-overview">
						<h1>Get the freedom you deserve.</h1>
        </section>
				<section id="plans">
					<h1 class="section-title">Choose Your Plan</h1>
					<p>Make sure you get the most for your money!</p>
				</section>
    </main>
</body>

</html>
```

```css
* {
	box-sizing: border-box;
}

body {
	font-family: "Montserrat", sans-serif;
	margin: 0;
}

#product-overview {
	background: #ff1b68;
	width: 100%;
	height: 528px;
	padding: 10px;
	border: 5px solid black;
	margin: 10px;
	box-sizing: border-box;
}

.section-title {
	color: #2ddf5c;
}

#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```