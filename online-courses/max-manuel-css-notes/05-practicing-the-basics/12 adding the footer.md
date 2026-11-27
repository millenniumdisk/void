there are links in the footer but they lead nowhere

they are just added to look nice in the web page

add a main-footer class so that if we add a second or more footer anywhere in the same page, we won't need to refactor code to not target the other footer (by using a tag selector footer)

when adding the footer, it will be added but in a different place so zoom out to see it in browser, remove height or width 100% in body to fix it

we are writing code from the start that will not break in the future instead of writing code that we will use again but we need to refactor it

there is a margin that collapsed at the top of footer

the margin is in ul and it merged with parent because of margin collapsing because it is the first and last or only child

text is in anchor so it can't be white

making text white don't work because they get browser default which is higher priority than inheritance so remove it and directly assign it to overwrite it
```css
.main-footer {
	background: black;
	padding: 32px;
	margin-top: 48px;
}
```

set margin and padding to 0 for ul
```css
.main-footer__links {
	list-style: none;
	margin: 0;
	padding: 0;
	text-align: center;
}

.main-footer__link {
	display: inline-block;
	margin: 0 16px;
}
```

remove link underline
```css
.main-footer__link a {
	color: white;
	text-decoration: none;
}

.main-footer__link a:hover,
.main-footer__link a:active {
	color: #ccc;
}
```

16px is default text size so multiply it to use as size in other places like padding or margin

anchor is the actual link but the list hold that so it constructs the link

we can use `main-footer a` as selector but `main-footer__link a` as selector is more precise and performant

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
			<section id="key-features">
				<h1 class="section-title">Many Good Reasons to Stick Around</h1>
				<ul class="key-feature__list">
					<li class="key-feature">
						<div class="key-feature__image">

						</div>
						<p class="key-feature__description">3,857,000 Trusting Customers</p>
					</li>
					<li class="key-feature">
						<div class="key-feature__image">

						</div>
						<p class="key-feature__description">99.999% Uptime Guarantee</p>
					</li>
					<li class="key-feature">
						<div class="key-feature__image">

						</div>
						<p class="key-feature__description">Lightning Fast CDN</p>
					</li>
				</ul>
			</section>
		</main>
		<footer class="main-footer">
			<nav>
			<ul class="main-footer__links">
				<li class="main-footer__link">
					<a href="#">Support</a>
				</li>
				<li class="main-footer__link">
					<a href="#">Terms of Use</a>
				</li>
			</ul>
			</nav>
		</footer>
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

.button:focus {
	outline: none;
}

#key-features {
	background: #ff1b68;
	margin-top: 80px;
	padding: 16px;
}

#key-features .section-title {
	color: white;
	margin: 32px;
}

.key-feature__list {
	list-style: none;
	margin: 0;
	padding: 0;
	text-align: center;
}

.key-feature {
	display: inline-block;
	width: 30%;
	vertical-align: top;
}

.key-feature__image {
	background: #ffcede;
	height: 128px;
	width: 128px;
	border: 2px solid #424242;
	border-radius: 50%;
	margin: auto;
}

.key-feature__description {
	text-align: center;
	font-weight: bold;
	color: white;
	font-size: 20;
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

.main-footer {
	background: black;
	padding: 32px;
	margin-top: 48px;
}

.main-footer__links {
	list-style: none;
	margin: 0;
	padding: 0;
	text-align: center;
}

.main-footer__link {
	display: inline-block;
	margin: 0 16px;
}

.main-footer__link a {
	color: white;
	text-decoration: none;
}

.main-footer__link a:hover,
.main-footer__link a:active {
	color: #ccc;
}
```