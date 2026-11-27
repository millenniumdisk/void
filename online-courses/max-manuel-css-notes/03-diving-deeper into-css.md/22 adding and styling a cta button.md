add a class to the other link that should look different

we got a `main-nav__item--cta` as name because it is like a state

we can overwrite style by using the new class

the order is important because they have the same specifity

they both have descendant combinator

they both target the anchor tag and they both have class at the beginning

this
```css
.main-nav__item a {

}
```
and this have the same specificity and target the same element so order is important to overwrite style
```css
.main-nav__item--cta a {
	
}
```

change the hover effect too

hover effects should also be at the last part because the order matters to overwrite removing of border
```css
.main-nav__item--cta a:hover,
.main-nav__item--cta a:active {
	color: #ff1b68;
	background: white;
	border: none;
}
```

```css
.main-nav__item a {
	color: #0e4f1f;
	text-decoration: none;
	font-weight: bold;
	padding: 3px 0;
}

.main-nav__item a:hover,
.main-nav__item a:active {
	color: white;
	border-bottom: solid 5px white;
}

.main-nav__item--cta a {
	color: white;
	background: #ff1b68;
	padding: 8px 16px;
	border-radius: 8px;
}

.main-nav__item--cta a:hover,
.main-nav__item--cta a:active {
	color: #ff1b68;
	background: white;
	border: none;
```