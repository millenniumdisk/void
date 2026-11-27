
we have a problem

div that contains link is not on the same line as the other links in nav because div is a block element

we can use combinator but a class is ok to use to select the div

direct child combinator
```css
.main-header > div {

}
```

we use it because there might be other divs in other places that will be added later so we want to be specific so only select divs that are a child of .main-header

it is generally better to use direct selectors like class selector

we want to move items inside nav element to right

we use text-align on on main-nav element to align text to right

inline-block elements will be treated as text

text-align is going to be inherited by the children but ul is inside nav which is inline-block so it only got enough space for the content

text-align right won't have an effect

we need to set a width

the width should be the width of our header - width of div at the beginning

we have a problem ul got an additional padding and it also got a margin at top and bottom
```css
.main-nav {
	display: inline-block;
	text-align: right;
}
```

ul got a padding and margin so reset them first then change width of main-nav navigation

setting none to list-style removes bullet points in list item but setting the padding to 0 will also remove them but list-style ensures there are no bullet points

```css
.main-nav__items {
	padding: 0;
	margin: 0;
	list-style: none;
}
```

set width of main-nav

we can set it to 100%

making the width of main-nav 100% makes it not fit and needs to have a new line
```css
.main-nav {
	display: inline-block;
	text-align: right;
	width: 100%;
}
```

we need 100% - width of div

reading the width of div in rendered page dev tools is not the best approach

later there is a better way

function helper

use calc function to minus the value from 100%

the fix is not solving the probelm still

even when removing the space div is taking, it is still in a new line

it is related to inline-block

it is important to know this behavior
```css
.main-nav {
	display: inline-block;
	text-align: right;
	width: calc(100% - 49px);
}
```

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
				<header class="main-header">
					<div>
						<a href="index.html">
						uHost
						</a>
					</div>
					<nav class="main-nav">
						<ul class="main-nav__items">
							<li class="main-nav__item">
								<a href="packages/index.html">Packages</a>
							</li>
							<li class="main-nav__item">
								<a href="customers/index.html">Customers</a>
							</li>
							<li class="main-nav__item">
								<a href="start-hosting/index.html">Start Hosting</a>
							</li>
						</ul>
					</nav>
				</header>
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
}

.section-title {
	color: #2ddf5c;
}

#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}

.main-header {
	background: #2ddf5c;
	width: 100%;
	padding: 8px 16px;
}

.main-header > div {
	display: inline-block;
}

.main-nav {
	display: inline-block;
	text-align: right;
	width: calc(100% - 49px);
}

.main-nav__items {
	padding: 0;
	margin: 0;
	list-style: none;
}

.main-nav__item {
	display: inline-block;
}
```