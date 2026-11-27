remove padding border and margin
```css
#product-overview {
	background: #ff1b68;
	padding: 20px;
	border: 5px black solid;
	margin: 20px;
}
```

the whitespace on top is from h1 element
```css
#product-overview {
	background: #ff1b68;
}
```

we will lose the default margin applied by body

width set to 100% is default so even if it is not explicitly placed in code, it is default behavior of block elements like section, div or h1

block elements always take full available width by default
```css
#product-overview {
	background: #ff1b68;
	width: 100%;
}
```
take 50% of the container's width
if the container got lesser width then take 50% of that smaller width
set the width to 50%, element will take 50% of main element's width which is a block element which got 100% width. if main changed to 50% width, then the element will take half of that

width is important because we don't want all elements to be 100% width of the page width
absolute value of 300px can be value instead of percentage

when height is 100%, it won't take full page height
it will get a bit bigger
it will only include height of the marging of h1
100% means the height we can take from container and not the web page height
100% height is the available area that can be taken from parent container
container got a dynamic height
it is only as big as its content that needs a specific space
```css
#product-overview {
	background: #ff1b68;
	width: 700px;
	height: 100%;
}
```

there is main element
main element height is set to 500px

we can change the size of the main area to make 100% height have an effect

in dev tools change height main element in element.style to 500px

if main is 100% height then it will only take 100% of its parent which is body so it is small again

set body height to 100%
set html element height to 100%
100% will now refer to overall window
we need to pass the 100% height down to get 100% height
set 100% to body and html too to set to page's 100% full height

so to style the height of an element relative to the height of the page

create a chain where you pass the page height down

width can be set to 100% and it means it can be removed since it is default
```css
#product-overview {
	background: #ff1b68;
	width: 100%;
	height: 528px;
}
```

pixels or percentage or another unit for width and height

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
	width: 100%;
	height: 528px;
}

.section-title {
	color: #2ddf5c;
}

#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```