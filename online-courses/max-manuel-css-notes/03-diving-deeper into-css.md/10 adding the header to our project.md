we want to add a navigation bar

we have header that is typically seen in web pages

we have links that are not working yet

we will turn the navigation bar into a non ugly one

select header

but we might have more than one header so we should not select header

header can also be used within a section not just navigation like a section header
```css
header {

}
```

use class instead

name can be anything but .main-header is good because header isn't going to be a section header

add class in html

we want a header that spans the full width, got green color as background color and padding so it is not touching the edge

width 100% is optional since it is a block element

we want items in navigation bar to be on left and right and not on top and bottom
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
					<nav>
						<ul>
							<li>
								<a href="packages/index.html">Packages</a>
							</li>
							<li>
								<a href="customers/index.html">Customers</a>
							</li>
							<li>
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
```