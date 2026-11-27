it is not the padding of the header that makes the links go to the next line because we got box sizing border box so padding is included in width calculations

the links are in a new line because in the html file, there are whitespace after div so just increase the px to account for those characters

the whitespace is considered a character and is added as an extra inline element

so we don't only have width of the element to subtract

if we remove the whitespace like in `</div><nav class="main-nav">`, the links will be in one line

just subtract more so use 54px instead of 49px

a cleaner solution will be encountered later

making the browser very small will make it go to the next line but it will be solved in responsive section
```css
.main-nav {
	display: inline-block;
	text-align: right;
	width: calc(100% - 54px);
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
	width: calc(100% - 54px);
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