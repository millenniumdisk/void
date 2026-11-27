margin won't create a new line because it is not included in width calculation

text decoration none could be inherited in theory but it is not happening

it would be overwritten by browser defaults because it directly target the element even if it is the lowest priority so it would overwrite inheritance

creating a class for each anchor list will be faster in performance but unless you will create the next facebook, a combinator is ok to use

the combinator selects child is also high performance
```css
.main-nav__item {
	display: inline-block;
	margin: 0 16px;
}

.main-nav__item a {
	color: #0e4f1f;
	text-decoration: none;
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
```