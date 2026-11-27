we want to add an effect to hover to the entire package but not just the anchor tag

it is the same since anchor is block and fills the entire space but the entire package includes the border unlike just anchor tag

there is no spread in box-shadow because third value is blur and fourth is spread
```css
.package:hover,
.package:active {
	box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
	border-color: #ff5454;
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
		<link href="https://fonts.googleapis.com/css?family=Montserrat:400,700" rel="stylesheet">
		<link rel="stylesheet" href="../shared.css">
		<link rel="stylesheet" href="packages.css">
	</head>
	<body>
		<header class="main-header">
			<div>
				<a href="../index.html" class="main-header__brand">
					uHost
				</a>
			</div>
			<nav class="main-nav">
				<ul class="main-nav__items">
					<li class="main-nav__item">
						<a href="index.html">Packages</a>
					</li>
					<li class="main-nav__item">
						<a href="../customers/index.html">Customers</a>
					</li>
					<li class="main-nav__item main-nav__item--cta">
						<a href="../start-hosting/index.html">Start Hosting</a>
					</li>
				</ul>
			</nav>
		</header>
		<main>
			  <section class="package" id="plus">
            <a href="#">
                <h1 class="package__title">Our PLUS Plan</h1>
                <h2 class="package__subtitle">The most popular choice of our customers.</h2>
                <p class="package__info">Benefit from increased storage and faster support to ensure that your mission-critical data and applications
                    are always available!</p>
            </a>
        </section>
        <section class="package" id="free">
            <a href="#">
                <h1 class="package__title">Our FREE Plan</h1>
                <h2 class="package__subtitle">An extremely solid start into our hosting world.</h2>
                <p class="package__info">Get started immediately at zero cost!</p>
            </a>
        </section>
        <section class="package" id="premium">
            <a href="#">
                <h1 class="package__title">Our PREMIUM Plan</h1>
                <h2 class="package__subtitle">All your enterprise needs. Instant support, guaranteed uptime. </h2>
                <p class="package__info">The best solution for small to large enterprises. Because hosting shouldn't be in the way!</p>
            </a>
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
main {
	padding-top: 32px;
}

.package {
	width: 80%;
	margin: 16px 0;
	border: 4px solid #0e4f1f;
	border-left: none;
}

.package:hover,
.package:active {
	box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
	border-color: #ff5454;
}

.package a {
	text-decoration: none;
	color: inherit;
	display: block;
	padding: 32px;
}

.package__subtitle {
	color: #979797;
}

.package__info {
	padding: 16px;
	border: 1px solid #0e4f1f;
	font-size: 20px;
	color: #0e4f1f;
	background: white;
}

#plus {
	background: rgba(213, 255, 220, 0.95);
}

#free {
	background: rgba(234, 252, 237, 0.95);
}

#premium {
	background: rgba(14, 79, 31, 0.95);
}

#premium .package__title {
	color: white;
}

#premium .package__subtitle {
	color: #bbb;
}
```