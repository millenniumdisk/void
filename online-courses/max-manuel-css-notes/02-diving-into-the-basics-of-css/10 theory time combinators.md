four important combinators

combinators allow us to be more clear about our rules and select elements by passing more information to the selector

you can combine multiple selectors and not just two and you can combine them with 4 type of combinators

adjacent sibling combinator (div + p)
general sibling combinator (div ~ p)
child combinator (div > p)
descendant combinator

adjacent sibling combinator
add a plus sign

you could combine multiple ones for all selectors (more than two). could be more like `div + p + a` (select a that is followed by p which is followed by div right away) to select anchor tags that are connected to paragraph and div

select anchor tags that are connected to p and div
```css
div + p + a {

}
```

```css
div + p {

}
```

general sibling combinator
use tilde symbol between the selectors we want to combine
```css
div ~ p {

}
```

child combinator
use greater than symbol
```css
div > p {

}
```

descendant combinator
use a whitespace
```css
div p {

}
```

adjacent sibling

applies styles to p elements that are after h2 elements in the same level (not nested)

assigns to all p that directly follow an h2 tag

elements share the same parent
second element comes immediately after first element

```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<h2>This is a heading</h2>
		<p>This is a paragraph</p>
		<h2>This is a heading</h2>
		<h3>This is a heading</h3>
		<p>This is a paragraph</p>
		<h2>This is a heading</h2>
		<p>This is a paragraph</p>
	</body>
</html>
```

```css
h2 + p {
	color: red;
}
```

```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<p>this is a paragraph</p>
		<a href="">this is a link</a>
		<div>
		</div>
		<p>this is a paragraph</p>
		<a href="">this is a link</a>
		<div>
			<p>this is a paragraph</p>
			<a href="">this is a link</a>
		</div>
	</body>
</html>
```

```css
div + p + a {
	background: green;
}
```


general sibling combinator
connected to previous combinator but more flexible
select all p that is in the same level of each other where h2 is before them. doesn't need to be h2 immediately before any p

elements should share the same parent
second element comes after first element but doesn't have to come directly after it

```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<h2>This is a heading</h2>
		<p>This is a paragraph</p>
		<h2>This is a heading</h2>
		<h3>This is a heading</h3>
		<p>This is a paragraph</p>
		<h2>This is a heading</h2>
		<p>This is a paragraph</p>
		<h2>This is a heading</h2>
		<div>
			<p>This is a paragraph</p>
		</div>
	</body>
</html>
```

```css
h2 ~ p {
	color: red;
}
```

child combinator
`div > p > a` also works where each element is a direct child of the other and it allows you to be very precise about which child you want to target

anchor should be a child of p where p is a child of div

select p that are children of div but not grandchildren

select specified elements that are a child of the first element but not deeply nested elements like grandchilds

apply styles if you are a direct child of an element 

second element should be a direct child of first element
```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<div>
			<h2>This is a heading</h2>
			<p>This is a paragraph</p>
			<article>
				<p>This is a paragraph</p>
			</article>
			<h2>This is a heading</h2>
			<p>This is a paragraph</p>
			<p>This is a paragraph</p>
			<p>This is a paragraph</p>
		</div>
	</body>
</html>
```

```css
div > p {
	color: red;
}
```

```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<div>
			<h2>This is a heading</h2>
			<p>This is a <a href="">This is a link</a> paragraph</p>
		</div>
		<div>
		</div>
		<p>This is a <a href="">This is a link</a> paragraph</p>
	</body>
</html>
```

```css
div > p > a{
	color: red;
}
```

descendant combinator
the level on which you are doesn't matter
it doesn't matter if p are direct child of the div or not
there is a div above them and that satisfies the condition to apply styles
doesn't need to be a direct parent
second element is a descendant of the first element (not direct child)

used most often

```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<div>
			<h2>This is a heading</h2>
			<p>This is a paragraph</p>
			<article>
				<p>This is a paragraph</p>
			</article>
		</div>
		<div>
		</div>
		<p>This is a paragraph</p>
	</body>
</html>
```

```css
div p {
	color: red;
}
```
use combinators if it allows you to be more precise
but direct selectors without combinators have a little bit better performance

combinators are not super bad
it matters what you combine

we are clear about the element which is h1 (worse performance if it is a star like in `#product-overview *` as selector). id is better performance like in `#product-overview h1` because there aren't many ids on the page. classes also have good performance
```css
#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```

combinator allows you to style elements you only want to style specifically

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