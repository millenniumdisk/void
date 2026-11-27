padding, border and margin are all optional

there is space in left and right

it is from body

body got a default margin. it is browser defaults

to prevent this, we can set margin: 0 in body to make our elements go to edges of our page in browser

if we look at h1, it got a space above and below which is margin which is default margin every h1 element has

section also got a margin below it

they overlap and it is margin collapsing

margin collapsing

two block elements next to each other vertically, their vertical margins will overlap into just one and the bigger one will be applied

bigger margin or space wins

there is margin collapsing so there is no bigger margin or space between elements

to work around this, it is good practice to use either margin-top or margin-bottom unless you don't worry about this collapsing occurring which can be a case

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