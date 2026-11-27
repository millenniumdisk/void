in dev tools, select the property and then click the arrow dropdown to see properties in the shorthand

the specific properties of shorthand will appear

background got properties inside because background is shorthand

padding also got a shorthand

margin is also a shorthand

padding-top, padding-right, padding-bottom and padding-left are long form properties

we got long form properties for each side of border so each side can be styled differently from the other sides

you can use margin-top to do things fast or use 4 values for shorthand of margin where the other that is not top will have 0 value

both can be used

images can be used as backgroud also and their position can be changed and other properties can be used on those but not on colors used as background

each side of border can also be assigned by using long form properties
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
	margin: 0;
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