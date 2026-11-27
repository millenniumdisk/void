each plan is in an article element

there is a subtitle in each plan

add class plan to each plan

class can be product instead

since we didn't use plans class, it will take full width

then we set plan class to have 30% width so they all fit in one row after changing display to inline block

text align in plan class will make text and inline elements to be centered

```css
.plan {
	background: #d5ffdc;
	text-align: center;
	padding: 16px;
	margin: 8px;
	display: inline-block;
	width: 30%;
	vertical-align: middle;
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
						<h1>FREE</h1>
						<h2>$0/month</h2>
						<h3>For hobby projects or small teams.</h3>
						<ul>
							<li>1 Workspace</li>
							<li>Unlimited Traffic</li>
							<li>10GB Storage</li>
							<li>Basic Support</li>
						</ul>
						<div>
							<button>CHOOSE PLAN</button>
						</div>
					</article>
					<article class="plan">
						<h1>RECOMMENDED</h1>
						<h1>PLUS</h1>
						<h2>$29/month</h2>
						<h3>For ambitious projects.</h3>
						<ul>
							<li>5 Workspaces</li>
							<li>Unlimited Traffic</li>
							<li>100GB Storage</li>
							<li>Plus Support</li>
						</ul>
						<div>
							<button>CHOOSE PLAN</button>
						</div>
					</article>
					<article class="plan">
						<h1>PREMIUM</h1>
						<h2>$99/month</h2>
						<h3>Your enterprise solution.</h3>
						<ul>
							<li>10 Workspaces</li>
							<li>Unlimited Traffic</li>
							<li>Unlimited Storage</li>
							<li>Priority Support</li>
						</ul>
						<div>
							<button>CHOOSE PLAN</button>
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