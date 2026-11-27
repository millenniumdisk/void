pseudo class allows us to define the style of a special state of an element like hover or active state (syntax is `:class_name`)

pseudo element allows us to define the style of a specific part of an element (syntax is `::element`)

you can see list of available pseudo class in mdn (standard ones)

other pseudo classes like one that allows you to select the first element of the given type

`:first-of-type` can be used to select the first p in a list of p siblings

so only select one p

there is only a couple that you will use

`:focus` is helpful for styling selected input elements

they allow us to control different states or to be more precise about what we want to select

there is also a list of pseudo elements

`::first-letter` can be used to style the first letter of an element like in a paragraph, differently from the rest

good for building block pages

newspaper style where the first letter is different

`::first-line` to style first line in an element

```css
p::first-letter {
	color: red;
	font-size: 20px;
}
```

`::after` psedu element

`::after` and `::before` allow you to render content through css helpful content that adds to design (not crucial page content since such content should always go to html for accessibility reasons)

when using `::after` we can use a special property that can be used only on `::after` and `::before` which is content property and it takes a string

content will be added to dom

it can be part of the content that can be clicked

can be used to render a helper icon after a text like in open a new tab

it is like we added a text in html after each links

we can also click on them

pseudo element control part

pseudo classes control what you select or state
```css
.main-nav__item a::after {
	content: " (Link)";
	color: red;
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
						<a class="main-header__brand" href="index.html">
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
}

.main-nav__item a:hover {
	color: white;
}

.main-nav__item a:active {
	color: white;
}
```