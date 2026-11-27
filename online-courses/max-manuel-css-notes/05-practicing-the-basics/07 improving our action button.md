the button in each plan got a default style assigned by the browser

we can't use button tag selector because there might be other buttons in the page and we don't want to use the same style for all buttons necessarily

add a class named button which will become the generic button class or style we can attach to any button but if there's another button in the page we want to have a different style, we just don't attach the class so we don't need to worry about conflicts where we need to overwrite properties just because we want to go back to default style

border got a default style set by the browser, padding too and other defaults when it comes to text of button like font

that is why the text in button doesn't look like the rest of the text in the web page

button inherits the font family from body but it is overwritten by direct style assignment to font assigned by browser so add a font property (inheritance is always overwritten by direct style assignment) 

we can use font-family instead of font property but we then keep the other overwritten font values so we use font property

we use font property to set font properties in one step

we target the overall font property so we use font property

font is shorthand for text properties

set font to inherit

inherit value forces the inherited styles to be applied so instead of using browser defaults, it will prioritize inheritance (technically that's not what happens, it just looks at what it would have inherited and directly assigns these styles) so we actually use the font family and the other font defaults we have on our page and we set up in our body

text size was also overwritten by broser defaults so the text size will change

the text will now look like the rest of our web page
```css
.button {
	background: #0e4f1f;
	color: white;
	font: inherit;
}
```

overwrite default border and padding

we need to change it to make it look like a button when hovering over it

default of cursor is default or pointer

we need to change the default cursor and put a value of pointer to it

there are other values to cursor

you can indicate something is clickable by setting cursor to pointer not just to buttons but other elements

active is when we're holding the button down
```css

.button {
	background: #0e4f1f;
	color: white;
	font: inherit;
	border: 1.5px solid #0e4f1f;
	padding: 8px;
	border-radius: 8px;
	font-weight: bold;
	cursor: pointer;
}

.button:hover,
.button:active {
	background: white;
	color: #0e4f1f;
}
```

we remove blue outline around button later

```html
<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8">
		<meta http-equiv="X-UA-Compatible" content="ie=edge">
		<title>uHost</title>
		<link rel="shortcut icon" href="favicon.png">
		<link href="https://fonts.googleapis.com/css?family=Anton" rel="stylesheet">
		<link href="https://fonts.googleapis.com/css?family=Montserrat:400,700" rel="stylesheet">
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<header class="main-header">
			<div>
				<a href="index.html" class="main-header__brand">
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
					<li class="main-nav__item main-nav__item--cta">
						<a href="start-hosting/index.html">Start Hosting</a>
					</li>
				</ul>
			</nav>
		</header>
		<main>
			<section id="product-overview">
				<h1>Get the freedom you deserve.</h1>
			</section>
			<section id="plans">
				<h1 class="section-title">Choose Your Plan</h1>
				<div>
					<article class="plan">
						<h1 class="plan__title">FREE</h1>
						<h2 class="plan__price">$0/month</h2>
						<h3>For hobby projects or small teams.</h3>
						<ul class="plan__features">
							<li class="plan__feature">1 Workspace</li>
							<li class="plan__feature">Unlimited Traffic</li>
							<li class="plan__feature">10GB Storage</li>
							<li class="plan__feature">Basic Support</li>
						</ul>
						<div>
							<button class="button">CHOOSE PLAN</button>
						</div>
					</article>
					<article class="plan plan--highlighted">
						<h1 class="plan__annotation">RECOMMENDED</h1>
						<h1 class="plan__title">PLUS</h1>
						<h2 class="plan__price">$29/month</h2>
						<h3>For ambitious projects.</h3>
						<ul class="plan__features">
							<li class="plan__feature">5 Workspaces</li>
							<li class="plan__feature">Unlimited Traffic</li>
							<li class="plan__feature">100GB Storage</li>
							<li class="plan__feature">Plus Support</li>
						</ul>
						<div>
							<button class="button">CHOOSE PLAN</button>
						</div>
					</article>
					<article class="plan">
						<h1 class="plan__title">PREMIUM</h1>
						<h2 class="plan__price">$99/month</h2>
						<h3>Your enterprise solution.</h3>
						<ul class="plan__features">
							<li class="plan__feature">10 Workspaces</li>
							<li class="plan__feature">Unlimited Traffic</li>
							<li class="plan__feature">Unlimited Storage</li>
							<li class="plan__feature">Priority Support</li>
						</ul>
						<div>
							<button class="button">CHOOSE PLAN</button>
						</div>
					</article>
				<div>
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
	background: url("freedom.jpg");
	width: 100%;
	height: 528px;
	padding: 10px;
}

.section-title {
	color: #2ddf5c;
	text-align: center;
}

#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}

.plan {
	background: #d5ffdc;
	text-align: center;
	padding: 16px;
	margin: 8px;
	display: inline-block;
	width: 30%;
	vertical-align: middle;
}

.plan--highlighted {
	background: #19b94c;
	color: white;
	box-shadow: 2px 2px 2px 2px rgba(0, 0, 0, 0.5);
}

.plan__annotation {
	background: white;
	color: #19b84c;
	padding: 8px;
	box-shadow: 2px 2px 2px 2px rgba(0, 0, 0, 0.5);
	border-radius: 8px;
}

.plan__title {
	color: #0e4f1f;
}

.plan__price {
	color: #858585;
}

.plan--highlighted .plan__title {
	color: white;
}

.plan--highlighted .plan__price {
	color: #0e4f1f;
}

.plan__features {
	list-style: none;
	padding: 0;
	margin: 0;
}

.plan__feature {
	margin: 8px 0;
}

.button {
	background: #0e4f1f;
	color: white;
	font: inherit;
	border: 1.5px solid #0e4f1f;
	padding: 8px;
	border-radius: 8px;
	font-weight: bold;
	cursor: pointer;
}

.button:hover,
.button:active {
	background: white;
	color: #0e4f1f;
}

.main-header {
	background: #2ddf5c;
	width: 100%;
	padding: 8px 16px;
}

.main-header > div {
	display: inline-block;
	vertical-align: middle;
}

.main-header__brand {
	color: #0e4f1f;
	text-decoration: none;
	font-weight: bold;
	font-size: 22px;
}

.main-nav {
	display: inline-block;
	text-align: right;
	width: calc(100% - 74px);
	vertical-align: middle;
}

.main-nav__items {
	padding: 0;
	margin: 0;
	list-style: none;
}

.main-nav__item {
	display: inline-block;
	margin: 0 16px;
}

.main-nav__item a {
	color: #0e4f1f;
	text-decoration: none;
	font-weight: bold;
	padding: 3px 0;
}

.main-nav__item a:hover,
.main-nav__item a:active {
	color: white;
	border-bottom: solid 5px white;
}

.main-nav__item--cta a {
	color: white;
	background: #ff1b68;
	padding: 8px 16px;
	border-radius: 8px;
}

.main-nav__item--cta a:hover,
.main-nav__item--cta a:active {
	color: #ff1b68;
	background: white;
	border: none;
}
```