add class to list items

use display to change how list items are positioned

```css
.main-nav__item {
	display: inline-block;
}
```

use a way of naming called bem to make sure we don't reuse names and that we are clear on what we want to do

block element modifier

a way to name classes

we are in main navigation that is why main-nav, we are in a single list item that is why __item in main-nav__item name

add it to unordered list too but as main-nav__items and just main-nav to nav element

inline elements are displayed in one line unless they don't fit anymore and only take what space they need for its content

block elements take the full width except the padding, margin and space taken by other elements

display can change inline to block or inline-block

display can have none as value

ex. of inline is anchor

both inline and block use box model

we can't set top and bottom margin in an inline element because that's not how inline elements work

inline are not positioned in flow unlike block elements

they don't take a new line

display can change behavior

inline is default value for display but block can be used as value

an inline followed by a block element will make the block element go to next line because it need to take the full width

ex. of block elements are ul, li, nav, section, etc.

when display is set to none, element is taken out of visible document flow and also removed (it is not invisible or transparent) and other elements will take its space

none doesn't remove element from dom

display set to none can be used with buttons and javascript to show modal windows or show other things like an html element

changing inline to block and vise versa isn't that much useful

inline-block mixes behavior of inline and block elements

inline-block elements can go next to each other but still behave like block elements so we can set top and bottom margins, paddings, etc.

inline-block only take as much space as needed because they behave like inline elements in one line and they have a box like block elements and padding and other things can be set

setting top and bottom margins and paddings can't be done to an inline element

setting a padding to an anchor tag only changes left and right but not top and bottom

we can apply top and bottom and left and right padding to an inline-block element

flexbox is a better way to position elements next to each other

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
				<header class="main-header">
					<div>
						<a href="index.html">
						uHost
						</a>
					</div>
					<nav class="main-nav">
						<ul class="main-nav__items">
							<li class="main-nav__item">
								<a href="packages/index.html">Packages</a>
							</li>
							<li class="main-nav__item">
								<a href="customers/index.html">Customers</a>
							</li>
							<li class="main-nav__item">
								<a href="start-hosting/index.html">Start Hosting</a>
							</li>
						</ul>
					</nav>
				</header>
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
* {
	box-sizing: border-box;
}

body {
	font-family: "Montserrat", sans-serif;
	margin: 0;
}

#product-overview {
	background: #ff1b68;
	width: 100%;
	height: 528px;
	padding: 10px;
}

.section-title {
	color: #2ddf5c;
}

#product-overview h1 {
	color: white;
	font-family: "Anton", sans-serif;
}

.main-header {
	background: #2ddf5c;
	width: 100%;
	padding: 8px 16px;
}

.main-nav__item {
	display: inline-block;
}
```