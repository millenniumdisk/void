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
			  <section class="plan first-plan">
            <a class="plan-links" href="#">
                <h1 class="section-title">Our PLUS Plan</h1>
                <h2 class="section-subtitle">The most popular choice of our customers.</h2>
                <p class="section-description">Benefit from increased storage and faster support to ensure that your mission-critical data and applications
                    are always available!</p>
            </a>
        </section>
        <section class="plan">
            <a class="plan-links" href="#">
                <h1 class="section-title">Our FREE Plan</h1>
                <h2 class="section-subtitle">An extremely solid start into our hosting world.</h2>
                <p class="section-description">Get started immediately at zero cost!</p>
            </a>
        </section>
        <section class="plan plan-highlighted">
            <a class="plan-links" href="#">
                <h1 class="section-title">Our PREMIUM Plan</h1>
                <h2 class="section-subtitle">All your enterprise needs. Instant support, guaranteed uptime. </h2>
                <p class="section-description">The best solution for small to large enterprises. Because hosting shouldn't be in the way!</p>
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
.plan {
	background:rgb(231, 245, 231);
	border: 5px solid rgb(4, 61, 4);
	padding: 40px;
	margin: 20px 0;
	height: 350px;
	width: 60%;
}

.plan:hover,
.plan:active {
	border: 5px solid rgb(255, 0, 0);
	box-shadow: 2px 2px 2px 2px rgba(0, 0, 0, 0.3);
}

.first-plan {
	background: rgb(204, 239, 204);
}

.plan-links {
	text-decoration: none;
}

.section-title {
	color: black;
}

.section-subtitle {
	font-size: 32px;
	color: grey;
}

.section-description {
	background: white;
	color: black;
	padding: 22px;
	font-size: 28px;
	border: 2px solid black;
}

.plan-highlighted {
	background: rgb(4, 61, 4);
}

.plan-highlighted .section-title {
	color: white;
}
```