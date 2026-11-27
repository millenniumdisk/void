we don't want want the h1 in the second section to have anton as font family because

it is inherited from h1 selector

we want to use the default font family

we can use inherit

inherit means we want to use inherited style

inherit increases specifity of inheritance for that specific property

the font family becomes montserrat but it only looks it isn't used in dev tools

this isn't the best way because if we have another h1 which have a different class but should also use the default font family, we also need to add font-family: inherit to its class too

we want that only first h1 to get a font family instead of all h1 by default

instead of excluding anything that does not get it, we should only make the first h1 get a font family

we can assign a class or id to the first h1

we can use a class and name it first-section-title but it won't get reused and it means that next h1 should have a second-section-title as name and so it is inconvenient to change a lot of names

an id can be used and it won't be super bad but there is already an id in the section so semantically we might not want that

we can use a combinator instead of id
```css
.section-title {
	color: #2ddf5c;
	font-family: inherit;
}
```

we should only specifically tell a specific h1 to get a style while the rest are not affected instead of
styling all h1 and then specifying which shouldn't get the style

we can add class or id to first h1 but first section already got an id

we can use a combinator

combinator
allows us to combine multiple selectors to be more precise on what to select

add a combinator to h1 selector to narrow down what h1 we want to select

we want to select any h1 that is inside of an element with the id of product-overview

select any h1 that is inside product-overview id

h1 doens't need to be a direct child so there could be elements in between it can be a grandchild
```css
#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```

only first h1 will get anton as font family and the other won't because font family with inherit is removed

if we use combinators, we use a higher specificity so it is placed higher in dev tools even if h1 selector is placed last in css file

combinator that makes us select any h1 that is inside or nested of any element with the id specified

combinators have higher specifity even if a element or tag selector is last than the combinator, the combinator will be applied

the rule with more information is higher priority than element selector with less information or less specific

a more specific selector or selector with more information got a higher specificity

we are not using inheritance

we are not inheriting a style from the id

we are setting a style for h1 that are inside the id

inheritance happens automatically while combinators is about explicitly selecting elements
```css
#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```

```html
<section id="product-overview">
	<div>
		<h1>Get the freedom you deserve.</h1>
	</div>  
</section>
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
}

.section-title {
	color: #2ddf5c;
}

#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}
```