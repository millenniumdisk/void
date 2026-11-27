we have different selectors in order to have different styles for each elements

the class overwrites the previous rule because it is higher priority than an element or tag selector
only specific properties gets overwritten
the css file is also parsed from top to bottom so the bottom one is applied when two styles are of the same priority or specificity
multiple rules affect the same element even if they have different priorities and about different properties

```css
h1 {
	color: white;
	font-family: "Anton", sans-serif;
}

.section-title {
	color: #2ddf5c;
}
```

you can see in dev tools the applied css rules and their order is by highest to lowest priority

you can also right click on element in browser to see it inspected in dev tools

topmost styles in dev tools are highest in priority that is why they are on the top

the topmost empty style is inline style

there are browser defaults after the top most style that have lowest priority

specifity

inline styles have the highest priority

class selector has the next priority followed by element or tag selector

if the same selector exist, the one placed at the most bottom part got a higher priority because the file is parsed from top to bottom

cascading means multiple rules can be applied to the same element

these may lead to rule conflicts

specifity is used to resolve conflicts

tag selector and pseudo element :: selector got the lowest priority
universal or star selector got a low priority

same level
higher priority are class, pseudo class : and [attribute] selectors
if there is conflict, the last one in the file is used

pseudo class for controlling hover effects on an element

id selector got a higher priority than class selector no matter where id selector is in the file

inline styles are at the highest priority

inheritance is related to specifity

use all of them but not inline selectors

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

.section-title {
	color: #2ddf5c;
}

h1 {
	color: white;
	font-family: "Anton", sans-serif;
}

h1 {
	font-family: sans-serif;
}
```