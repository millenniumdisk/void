element selector or tag selector

set equal style for all these elements (select all h1)
```css
h1 {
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
		<h1>This is a heading</h1>
		<p>This is a paragraph</p>
		<div>This is a div</div>
	</body>
</html>
```

class selector

starts with a dot and then the name of the class instead of the tag name

apply style to all elements with the same class

add class attribute in html to add class to element
```html
<h1 class="blog-post">This is a heading</h1>
```
make text to red for all elements with the class blog-post
```css
.blog-post {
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
		<h1 class="blog-post">This is a heading</h1>
		<p class="blog-post">This is a paragraph</p>
		<div class="blog-post">This is a div</div>
	</body>
</html>
```

universal selector

use universal selector if we want to set a certain style to all elements on the entire page
universal selector by using star selector
style all element on the page
rarely used

```html
<h1>This is a heading</h1>
<p class="blog-post">This is a paragraph</p>
```
```css
* {
	color: green;
}
```

```html
<!DOCTYPE html>
<html>
	<head>
		<link rel="stylesheet" href="main.css">
	</head>
	<body>
		<h1>This is a heading</h1>
		<p class="blog-post">This is a paragraph</p>
	</body>
</html>
```

id selectors

start with a hash tag symbol then the name of the id
id only exists once on a page
apply style to one single element
select elements by id and apply style
add id attribute in html
since id can only be unique, only one element can be selected with one id
```html
<h1 id="main-title">This is a heading</h1>
```
```css
#main-title {
	color: blue;
}
```

attribute selectors
enclose the attribute in square brackets
the last type of the main selectors
select elements by the attribute they have and this can select multiple elements
set style to all elements with the specified attribute or attributes
a button with the disabled attribute
```html
<button disabled>This is a button</button>
```

select all buttons or elements with disabled
```css
[disabled] {
	color: violet;
}
```
ids are not an attribute that you only add because you want to style the element

ids allow you to add a hashtag at the end of your url and the browser will jump to that element in the page by scrolling down

id can be added to element so the browser will jump to that element by adding # to the end of url

class can be added to select only h1 in second section

css is case insensitive but not in values

kebab case in css

classes can be reused unlike ids

assign multiple classes with space
`class="section-title article-title"`

multiple classes
```html
<h1 class="section-title highlighted">Choose Your Plan</h1>
```

```css
.section-title {
	color: pink;
}

.highlighted {
	background: green;
}
```

class selector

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
		<link href="https://fonts.googleapis.com/css2?family=Anton&display=swap" rel="stylesheet">

		<link rel="stylesheet" href="main.css">
</head>

<body>
    <main>
        <section id="product-overview">
            <h1>Get the freedom you deserve.</h1>
        </section>
				<section id="plans">
					<h1 class="section-title">Choose Your Plan</h1>
				</section>
    </main>
</body>

</html>
```

```css
#product-overview {
	background: #ff1b68;
}

h1 {
	color: white;
	font-family: "Anton", sans-serif;
}

.section-title {
	color: #2ddf5c;
}
```