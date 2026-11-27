padding adds space around content of an element

padding of section is added after margin of h1 child element's margin

padding and margin shouldn't overlap

border is shorthand for 3 properties: width, color and style of border

shorthand is shorter way of writing css

we still see some space in left and right after adding margin

shorthand
```css
#product-overview {
	background: #ff1b68;
	padding: 20px;
	border: 5px black solid;
}
```

without shorthand
```css
#product-overview {
	background: #ff1b68;
	padding: 20px;
	border-style: solid;
	border-color: black;
	border-width: 5px;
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
body {
	font-family: "Montserrat", sans-serif;
}

#product-overview {
	background: #ff1b68;
	padding: 20px;
	border: 5px black solid;
	margin: 20px;
}

.section-title {
	color: #2ddf5c;
}

#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```