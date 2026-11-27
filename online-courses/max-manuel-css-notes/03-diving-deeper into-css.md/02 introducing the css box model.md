we can change how the box background of h1 looks like its height and removing whitespace around it by working with the box model

every element in html is interpreted as a box by css

we can use dev tools to see that box and it got a value displayed for height and width

every element got a content which is blue area in dev tools

we can add a padding

there is no padding since there is a - in dev tools

padding is internal space between content and border

we can add a border to each element

a border surrounds an element and comes after the padding

margin is spacing around an element

margin is not part of the core element unlike border and padding

margin is distance between the element and its next sibling

there is default margin in h1 set by browser

webkit margin before
webkit margin after
are the default browser margin

margin is orange area in dev tools

margin goes outside of the surrounding section container because it is not part of the element. it is not part of the content and not part of the section

content of element is also content of section

block level

inline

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
}

.section-title {
	color: #2ddf5c;
}

#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```