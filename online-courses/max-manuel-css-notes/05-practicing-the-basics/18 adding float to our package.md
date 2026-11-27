we can't use text align to position middle section to right side

we can't turn middle section to an inline element or inline block

we can use float

float is a feature that isn't used that often

float is used a lot in the past

there are problems with floats

better ways are like flex box

float can be useful

floating elements can be useful to position some elements differently in your document flow

float means you overwrite the default positioning and tell the browser to push an element to the left or right of the page

you can also take an element out of a document flow with float and this is why we're not using floats often because you rarely want this

float the middle section to the right, the third section will be under the middle section and it will occupy the previous space

it will float around the element

float is great for positioning image in text and make sure that the text actually flows around the image

it is not as great for positioning block elements because the text wil respond to it while the other block elements won't respond to it

we have to keep its space reserved and tell the other block elements that come after it that they shouldn't respect any previous float

we do this with a little hack and that is why we don't really use floats for positioning anymore, it is ugly

you add an additional helper div after the element you've floated with any class but clearfix as name is common

we can use left or right as value to float
```css
#free {
	background: rgba(234, 252, 237, 0.95);
	float: right;
}
```

clear floats on both sides, left and right

this means any elements coming after that class will not respect previous floats
```css
.clearfix {
	clear: both;
}
```

flex box makes positioning much easier and cleaner than float

float is available and it is great for positioning images or text where you want the content to float around or to flow around but if you want to use it for positioning elements on your page layout, try to avoid it, if you do it, clearfix clears the float to keep the other elements in their place

there will be a problem when hovering on the free plan, the border won't highlight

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
				<div class="clearfix"></div>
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

.clearfix {
	clear: both;
}

#plus {
	background: rgba(213, 255, 220, 0.95);
}

#free {
	background: rgba(234, 252, 237, 0.95);
	float: right;
	border-right: none;
	border-left: 4px solid #0e4f1f;
	text-align: right;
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