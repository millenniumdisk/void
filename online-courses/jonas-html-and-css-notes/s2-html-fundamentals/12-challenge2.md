codepen.io

html entity reference css tricks

&rarr; - right arrow html entity

<img> can use images that are stored online by using the external website's link

a product item can be inside an article element

the product name can be h2 because it is part of a bigger page

```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Drip Nation</title>
</head>
<body>
	<article>
		<h2>Converse Chuck Taylor All Star Low Top</h2>
		<img
			src="https://i.ibb.co/Jr7Wh1d/challenges.jpg"
			alt="Converse Chuck Taylor All Star Shoe"
			width="250"
			height="250">
		<p><strong>$65.00</strong></p>
		<p>Free Shipping</p>
		<p>Ready to dress up or down, these classic canvas Chucks are an everyday wardrobe staple.</p>
		<a href="#">More information &rarr;</a>

		<h3>Product details</h3>
		<ul>
			<li>Lightweight, durable canvas sneaker</li>
			<li>Lightly padded footbed for added comfort</li>
			<li>Iconic Chuck Taylor ankle patch.</li>

			<form action="" method="post">
				<button type="submit">Add to cart</button>
			</form>
		</ul>
	</article>
</body>
</html>
```