inheritance means the element also inherits some styles of the parent element

set a global default font

we don't want to use anton for all h1

use star selector for a global rule but the h1 tag selector comes after star selector so it got updated and so anton is still applied

star selector or universal selector to give any element a certain style

since star selector got the lowest priority, it can't change font family so we change the style of body

star selector is inefficient the way css has now to parse all our elements on the screen

we will use star selector but not for a global font family

for a global font family

style the body

body wraps all other content

use montserrat

we use body to apply style to all elements in the page

this is a better way of doing this because it is efficient

h1 should inherit the style but it didn't

it should be inherit even if body isn't the direct parent

some styles are passed down to child from parent

inheritance has a very low specificity even below the browser defaults

styles are applied because an element is selected directly like in element selector, class selector, id selector, universal selector, attribute selector and so the specificty is higher than inheritance where you don't directly select an element

if we add a p tag in html, it will have montserrat
```css
* {
	font-family: sans-serif;
}

#product-overview {
	background: #ff1b68;
}

.section-title {
	color: #2ddf5c;
}

h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```

some styles are passed down through inheritance

inheritance got a low specifity

it is at the bottom

inheritance is important for passing down styles without explicitly selecting an element for font sizes, font families to have one style for majority of text on screen

directly selecting an element will overwrite inheritance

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

h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```