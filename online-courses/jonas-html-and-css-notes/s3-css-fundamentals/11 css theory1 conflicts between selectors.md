conflicting selectors

when css rules select the same element, all rules will apply to the element
resolve conflicting declarations
multiple declarations for the same element
the highest priority are id selectors
if there are multiple id selectors, the last one will be applied
it is more complicated in reality that this (cascade and selector specifity are involved)
next in priority is class or pseudo class selector, if there are multiple class or pseudo class, the last one is applied
next is element selector if there are no id or class selector, if there are multiple then the last one is applied
next is universal selector * which got the lowest priority
inline styles are higher priority than id selectors
don't use inline styles
the highest is the declarations marked with important keyword which is a hack as a last resort to resolve conflicts in css but should usually not be used
```html
<p id="author-text" class="author">
	Posted by Laura Jones on Monday, June 21st 2027
</p>
```
declaration marked as important
inline style
id selector
class or pseudo class selector
element selector
universal selector

id selector font-size is applied for font-size but other properties are also applied
```css
.author {
	font-style: italic;
	font-size: 18px;
}

#author-text {
	font-size: 20px;
}

p, li {
	font-family: sans-serif;
	color: #444444;
	font-size: 22px;
}
```

we can add two classes by using space
```html
<p id="copyright" class="copyright text">Copyright &copy; 2027 by The Code Magazine.</p>
```
if we hover in vs code to the selector, we can see 1, 0, 0 in selector specifity
so it is 1 in first position which got the highest priority
second got 0, 1, 0 so second priority
last priority is 0, 0, 2
dev tools inspect will show which style is applied and which isn't applied if it got a strikethrough
```css
#copyright {
	color: red;
}

.copyright {
	color: blue;
}

.text {
	color: yellow;
}

/* descendant selector will get p inside footer */
footer p {
	color: green;
}
```

link pseudo class have priority over element selector since pseudo classes are higher in priority
```css
a:link {
	color: #1098ad;
	text-decoration: none;
}

a:visited {
	/* color: #777; */
	color: #1098ad;
}


a:hover {
	color: orangered;
	font-weight: bold;
	/*
	shorthand multiple values
	text decoration line
	text decoration style
	text decoration color
	dotted can be wavy
	dotted can be removed
	*/
	text-decoration: underline orangered;
}

a:active {
	background-color: black;
	font-style: italic;
}

a {
	color: red;
}
```

important keyword will make property prioritized
use simpler selectors instead important keyword
don't add too much nesting or don't add too many ids and classes all in the same selector
```cs
footer p {
	color: green !important;
}
```